# Agent Applications — agente de búsqueda de prácticas

Agente que **encuentra, evalúa y postula a ofertas de prácticas** de forma automática, construido sobre una arquitectura AWS de producción real: serverless, infraestructura como código, colas y observabilidad.

Se desarrolla y prueba en el **AWS Learner Lab**, pero todo queda en Terraform: el día que exista una cuenta AWS propia, se despliega lo mismo con un solo `terraform apply`.

> 📄 Documentación completa en [`docs/`](docs/):
> - [`plan-aws-resumen.pdf`](docs/plan-aws-resumen.pdf): arquitectura, límites del Learner Lab, plan por semanas, costos y seguridad.
> - [`plan-aws-completo.pdf`](docs/plan-aws-completo.pdf): lo anterior más la implementación (stack, estructura del repo, diseño del código, modelos de datos, código clave, paso a paso y CI).

---

## Cómo funciona

1. **EventBridge** dispara cada ciclo.
2. **Step Functions** encadena los agentes: el **Recolector** lee las alertas de Gmail y el **Evaluador** puntúa cada oferta contra el perfil.
3. Todo queda en **RDS PostgreSQL (+ pgvector)** y **S3**.
4. El **Reportero** envía un reporte semanal y cada oferta buena llega a **Telegram** para aprobarla o descartarla con un toque.
5. Las ofertas aprobadas entran a una cola **SQS**.
6. Un **worker en tu PC** (Playwright con perfil persistente) consume la cola y postula con tus sesiones guardadas.

La única pieza fuera de AWS es el navegador que postula: necesita tu IP residencial y tus sesiones, así que corre en tu PC y procesa la cola cuando está encendida. Si la PC está apagada, nada se pierde.

```mermaid
flowchart LR
    EB[EventBridge Scheduler] --> SF[Step Functions]
    subgraph AWS
        SF --> REC[Lambda Recolector]
        SF --> EVA[Lambda Evaluador]
        REP[Lambda Reportero]
        TGH[API Gateway + Lambda<br/>webhook Telegram]
        RDS[(RDS PostgreSQL<br/>+ pgvector)]
        S3[(S3)]
        SQS[[SQS]]
        SM[Secrets Manager]
        CW[CloudWatch]
    end
    GMAIL[Gmail - alertas] --> REC
    REC --> S3
    REC --> RDS
    EVA --> RDS
    EVA <--> LLM[API de Anthropic<br/>Haiku / Sonnet]
    REP --> S3
    REP --> TG[Telegram]
    TG --> TGH
    TGH -->|aprobada| SQS
    SQS --> W[Worker en tu PC<br/>Python + Playwright]
    W --> ATS[Portales ATS<br/>Greenhouse, Lever...]
    W --> RDS
```

## Arquitectura

| Capa | Servicio | Por qué este |
|---|---|---|
| Programación | EventBridge Scheduler | Cron administrado, sin servidor encendido |
| Orquestación | Step Functions | Reintentos, estados e historial visual de cada corrida |
| Agentes | Lambda (Python, imagen de contenedor) | Pagas solo cuando corre; cada agente se despliega por separado |
| LLM | API de Anthropic (Haiku y Sonnet) | Haiku para volumen, Sonnet para criterio y redacción |
| Datos | RDS PostgreSQL + pgvector | Datos relacionales y embeddings en la misma base |
| Archivos | S3 | CVs adaptados, reportes y ofertas crudas para reprocesar |
| Cola | SQS | Desacopla AWS de tu PC |
| Aprobaciones | API Gateway + Lambda + bot de Telegram | Aprobar desde el celular con un toque |
| Secretos y logs | Secrets Manager, CloudWatch, Langfuse | Claves fuera del código; trazas de cada llamada al LLM |
| Infraestructura | Terraform | Todo reproducible y portable a una cuenta real |

### Adaptaciones al Learner Lab

| Límite | Solución |
|---|---|
| Sesiones de 4 h, EC2 se detiene | Todo serverless, sin EC2 |
| No se pueden crear roles IAM | Variable `role_arn` en Terraform → `LabRole` en el lab, roles de mínimo privilegio en producción |
| Credenciales temporales | `terraform apply` desde la PC; en producción, GitHub Actions con OIDC |
| Presupuesto ~100 USD | Sin NAT Gateway, Lambdas fuera de VPC, RDS público con SSL obligatorio; apagar RDS cuando no se usa |
| Bedrock puede no estar habilitado | API de Anthropic directa con la clave en Secrets Manager |
| La cuenta termina con el curso | Infra en el repo y respaldo semanal (`pg_dump` a S3 y a la PC) |

Región: `us-east-1`.

## Stack

- **Python 3.12** como único lenguaje de aplicación, gestionado con **uv** + `pyproject.toml`
- **Pydantic v2** para contratos de datos y validación de toda salida del LLM
- **SDK `anthropic`** (salidas estructuradas vía tool use), embeddings con `voyageai` u `openai`
- **LangGraph** para el ciclo agéntico del Redactor (buscar → redactar → verificar → reescribir)
- **PostgreSQL 16 + pgvector**, psycopg 3, Alembic
- **Gmail API** (`google-api-python-client`), **Playwright**, **httpx** contra la Bot API de Telegram
- **boto3**, **tenacity**, **structlog**, **langfuse**, **Jinja2**
- **Terraform**, **Docker**, **pytest / ruff / mypy / pre-commit**, **GitHub Actions**

## AI engineering

Las prácticas de ingeniería de IA del proyecto, en un solo lugar:

| Práctica | Cómo se aplica |
|---|---|
| Salidas estructuradas | Tool use + validación con **Pydantic** de toda salida del LLM antes de tocar la base o un formulario |
| Enrutamiento de modelos | **Haiku** para volumen (clasificar correos, resúmenes), **Sonnet** para puntaje final y redacción |
| RAG / embeddings | **pgvector**: filtro por similitud CV ↔ oferta y búsqueda de historias STAR para el Redactor |
| Grafo agéntico | **LangGraph** en el Redactor: ciclo con estado, condiciones y checkpoints |
| Evals | 100–150 ofertas etiquetadas; **precision@k**, recall y matriz de confusión por versión de prompt |
| Observabilidad LLM | **Langfuse**: costo, latencia, tokens y prompt de cada llamada |
| Prompts versionados | Plantillas **Jinja2** (`evaluador_v1.j2`, `v2`…) comparadas con evals |
| Guardrails | Texto externo delimitado como datos (anti prompt injection), verificación de veracidad contra el CV |
| Control de costos | Filtro barato por embeddings antes del LLM y tope de gasto por corrida |
| Human-in-the-loop | Aprobación por Telegram y clasificación verde / amarillo / rojo antes de enviar |

### Redactor con LangGraph

Step Functions orquesta el pipeline entre agentes; LangGraph se usa **dentro** del Redactor, donde hay un ciclo real de razonamiento con reintentos condicionales:

```mermaid
stateDiagram-v2
    [*] --> buscar_historias
    buscar_historias --> redactar
    redactar --> verificar
    verificar --> [*]: todo respaldado (verde)
    verificar --> reescribir: afirmación sin respaldo
    reescribir --> verificar: intentos < 2
    reescribir --> amarillo: intentos agotados
    amarillo --> [*]
```

- **buscar_historias**: recupera de pgvector las historias STAR más afines a la pregunta y a la oferta.
- **redactar**: Sonnet escribe la respuesta usando solo el CV y esas historias.
- **verificar**: compara cada afirmación con las fuentes (salida estructurada con Pydantic).
- **reescribir / amarillo**: corrige lo no respaldado; si no lo logra, la postulación pasa a revisión humana.

## Diseño del código

Arquitectura **hexagonal (puertos y adaptadores)**: la lógica de los agentes no sabe si habla con AWS o con tu PC.

| Capa | Contiene | Puede importar |
|---|---|---|
| `domain` | Modelos Pydantic y máquina de estados | Nada externo |
| `ports` | Interfaces: `LLM`, `Repositorio`, `Correo`, `Cola`, `Almacen` | `domain` |
| `agents` | Lógica de cada agente | `domain`, `ports` |
| `adapters` | Anthropic, Postgres, Gmail, SQS, S3, Telegram | `domain`, `ports`, librerías |
| `handlers`, `worker`, `cli` | Arman adaptadores y llaman al agente | Todo |

Reglas:
- **Los agentes no se llaman entre sí**: Step Functions pasa solo IDs y cada agente lee/escribe en la base.
- **Idempotencia**: `doc_id` es clave única; cada transición valida el estado de origen.
- **Un solo escritor de estado**: `repo_postgres.cambiar_estado()`, que siempre registra un `Evento`.
- **Local igual que AWS**: `ENTORNO=local|aws` elige los adaptadores (en local, la cola es una tabla y el almacén una carpeta).
- **Handlers delgados** (~10 líneas); la lógica testeable vive en `agents/`.

## Estructura del repo (objetivo)

```
├── pyproject.toml
├── docker-compose.yml          # Postgres + pgvector local
├── Dockerfile.lambda           # imagen única para todas las Lambdas
├── .env.example
├── src/jobagent/
│   ├── config.py
│   ├── domain/                 # models.py, estados.py
│   ├── ports/
│   ├── adapters/               # llm_anthropic, embeddings, repo_postgres, gmail, cola_sqs, s3, telegram
│   ├── agents/                 # recolector, evaluador, reportero, redactor (grafo LangGraph)
│   ├── prompts/                # plantillas Jinja2 versionadas
│   ├── handlers/               # entradas de Lambda
│   ├── worker/                 # corre en tu PC: main, clasificador, portales/
│   └── cli.py                  # jobagent evaluar --local
├── migrations/                 # Alembic
├── data/                       # perfil.yaml, cv_base.md, banco_historias.md
├── evals/                      # ofertas etiquetadas + run_evals.py
├── tests/                      # unit/ e integration/
├── infra/                      # Terraform + statemachine.asl.json
├── docs/                       # planes en PDF
└── .github/workflows/ci.yml
```

## Plan de trabajo (7 semanas, ~6–8 h/semana)

Cada semana termina con algo que funciona de punta a punta.

- [ ] **Semana 1 — Base**: estructura del repo, Terraform con `role_arn` variable, S3, RDS + pgvector con las tablas `postulaciones`, `eventos`, `corridas`, `reportes`; claves en Secrets Manager.
- [ ] **Semana 2 — Ingesta**: Lambda Recolector que lee alertas de Gmail, guarda crudo en S3 y normalizado en RDS con deduplicación por `doc_id`.
- [ ] **Semana 3 — Evaluador**: filtro por similitud de embeddings + puntaje con Sonnet, salidas validadas con Pydantic; Step Functions encadena Recolector y Evaluador.
- [ ] **Semana 4 — Evals y observabilidad**: 100–150 ofertas etiquetadas, precision@k y recall por versión de prompt; Langfuse y alarmas en CloudWatch.
- [ ] **Semana 5 — Reporte y aprobaciones**: reporte semanal HTML (S3 + correo) y bot de Telegram para aprobar/descartar.
- [ ] **Semana 6 — Postulador híbrido**: cola SQS + worker en la PC que llena formularios; Redactor como grafo **LangGraph** (buscar historias → redactar → verificar → reescribir) y regla verde/amarillo/rojo.
- [ ] **Semana 7 — Pulido y portafolio**: tests, diagrama, video demo, costo por postulación y respaldo final.

## Costos

Casi todo el gasto es la base de datos; lo serverless cuesta centavos a este volumen.

| Servicio | Costo mensual aprox. |
|---|---|
| RDS PostgreSQL (micro, 24/7) | 13–16 USD — apagar fuera de sesión |
| Lambda, Step Functions, EventBridge, SQS | < 1 USD |
| S3 | < 1 USD |
| Secrets Manager | ~0,40 USD por secreto |
| CloudWatch | < 1 USD (retención de 14 días) |
| NAT Gateway | Evitarlo |

La API de Anthropic se paga aparte: Haiku para volumen, Sonnet solo para puntaje final y redacción, y un tope de gasto por corrida.

## Seguridad

- **Secretos** (Anthropic, Gmail, Telegram) solo en Secrets Manager; nunca en el repo ni en variables de Terraform.
- **Sesiones de portales**: el perfil del navegador vive solo en la PC, cifrado. Nunca se sube a S3.
- **Inyección de prompt**: el texto externo entra al prompt marcado como datos; toda salida del LLM pasa por Pydantic.
- **Veracidad**: cada afirmación de una respuesta abierta se verifica contra el CV y el banco de historias.
- **Límites duros**: el worker se detiene ante un CAPTCHA, no automatiza LinkedIn y tiene un tope diario por portal.
- **Trazabilidad**: cada acción queda en la tabla `eventos`.

## Calidad y CI

- Tests unitarios con adaptadores falsos (sin red) e integración contra el Postgres de docker-compose.
- `ruff`, `mypy --strict`, `pytest`, `terraform fmt -check` y `terraform validate` en cada push.
- Evals manuales solo cuando cambia un prompt, con el resultado en el pull request.

## Paso a producción

1. Cuenta AWS propia con alarma en AWS Budgets desde el primer día.
2. Cambiar `role_arn` por roles de mínimo privilegio y desplegar con GitHub Actions + OIDC.
3. Restaurar el último `pg_dump` en el nuevo RDS y ejecutar `terraform apply`.
