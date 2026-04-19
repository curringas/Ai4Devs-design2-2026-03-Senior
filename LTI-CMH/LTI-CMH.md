# LTI — ATS del Futuro

> Diseño de sistema por CMH  (Curro Martinez Hidalgo)· Abril 2026

---

## 1. Descripción del software LTI

### ¿Qué es LTI?

**LTI (Linked Talent Intelligence)** es una plataforma ATS (Applicant Tracking System) de nueva generación diseñada para transformar la manera en que las empresas atraen, evalúan y contratan talento. A diferencia de los ATS tradicionales, LTI sitúa la inteligencia artificial y la colaboración en tiempo real en el núcleo de cada proceso de selección, eliminando fricciones entre reclutadores y managers y reduciendo el tiempo de contratación hasta un 60%.

### Propuesta de valor

LTI es el primer ATS que combina **scoring objetivo por IA**, **colaboración sincronizada en tiempo real** y una **experiencia de usuario moderna tipo kanban**, todo en una sola plataforma accesible tanto para startups como para grandes corporaciones. Mientras los competidores ofrecen estas capacidades de forma parcial y aislada, LTI las integra de manera nativa.

### Ventajas competitivas

| Característica | LTI | Greenhouse | Workday | Lever | Teamtailor |
|---|:---:|:---:|:---:|:---:|:---:|
| Scoring automático con IA nativo | ✅ | Parcial | Parcial | Parcial | ❌ |
| Colaboración en tiempo real (sync) | ✅ | Asíncrona | Asíncrona | Asíncrona | Asíncrona |
| Pipeline visual drag & drop | ✅ | ✅ | ❌ | ✅ | ✅ |
| CV parsing con NLP avanzado | ✅ | Básico | Básico | Básico | Básico |
| Análisis predictivo de cultural fit | ✅ | ❌ | ❌ | ❌ | ❌ |
| Pricing accesible para startups | ✅ | ❌ | ❌ | Medio | ✅ |
| API abierta y webhooks | ✅ | ✅ | Limitada | ✅ | Limitada |
| Explicabilidad del score IA | ✅ | ❌ | ❌ | ❌ | ❌ |

### Funciones principales

1. **Gestión de ofertas de empleo**: Creación asistida por IA, publicación multicanal (LinkedIn, Indeed, web propia) y gestión del ciclo de vida completo de la oferta.
2. **Pipeline visual de candidatos**: Tablero kanban drag & drop con etapas configurables por empresa y posición; visibilidad total del estado de cada proceso.
3. **Criba automática con IA**: Parsing de CVs en PDF/DOCX, scoring objetivo basado en criterios definidos por el hiring manager, ranking automático con explicaciones en lenguaje natural.
4. **Evaluación colaborativa en tiempo real**: Comentarios, notas y puntuaciones compartidas entre reclutador y manager con sincronización instantánea y notificaciones push.
5. **Programación de entrevistas**: Integración nativa con Google Calendar y Outlook, gestión de disponibilidad y recordatorios automáticos para candidatos e interlocutores.
6. **Portal del candidato**: Experiencia transparente para el candidato con seguimiento del estado de su candidatura en tiempo real.
7. **Analítica e informes**: Dashboards de métricas clave (time-to-hire, source of hire, diversity metrics, pipeline velocity, predictive hiring).
8. **Integraciones**: HRIS (Workday, BambooHR), LinkedIn Recruiter, proveedores de background check, herramientas de firma digital.

### Lean Canvas

| Bloque | Contenido |
|---|---|
| **Problema** | 1. Los procesos de selección son lentos por falta de colaboración fluida entre reclutadores y managers. 2. Los ATS actuales tienen UX pobre y requieren formación extensa. 3. La criba manual de CVs es subjetiva, lenta y propensa a sesgos. |
| **Segmento de clientes** | Empresas medianas y grandes (50–5.000 empleados) con equipos de RRHH activos. Startups en fase de crecimiento acelerado (Series A/B). Consultoras de selección y ETTs. |
| **Propuesta de valor única** | El único ATS que combina IA de scoring objetivo, colaboración en tiempo real y pipeline visual en una plataforma intuitiva — reduciendo el time-to-hire un 60% sin curva de aprendizaje. |
| **Solución** | 1. Motor de IA para criba y scoring automático con explicabilidad. 2. Workspace colaborativo reclutador-manager con sincronización en tiempo real. 3. UX moderna con kanban visual y onboarding guiado en menos de 30 minutos. |
| **Canales** | Ventas directas B2B (inside sales), freemium para startups, marketplace de HRIS, partnerships con consultoras de RRHH, contenido SEO sobre hiring. |
| **Fuentes de ingresos** | SaaS mensual/anual por asiento activo (Starter / Growth / Enterprise). Add-ons de IA avanzada (análisis predictivo, diversity insights). Implementación y soporte premium. |
| **Estructura de costes** | Infraestructura cloud (AWS), equipo de ingeniería y producto, modelos de IA/ML (LLM APIs + modelos propios), marketing B2B, soporte al cliente. |
| **Métricas clave** | MRR y ARR, Churn rate mensual, Time-to-hire promedio de clientes, NPS, número de contrataciones procesadas, precisión del scoring IA (F1 score). |
| **Ventaja injusta** | Algoritmos de IA propietarios entrenados con datos de contratación reales + UX superior + equipo fundador con experiencia combinada en HR-tech e IA aplicada. |

---

## 2. Casos de uso principales

### UC1: Publicación y gestión de oferta de empleo

**Descripción**: El reclutador crea una nueva oferta de empleo en LTI, define el pipeline de selección con sus etapas, configura los criterios de scoring para la IA (habilidades requeridas, nivel de experiencia, formación), y publica la oferta en múltiples canales simultáneamente. El hiring manager puede revisar y aprobar la oferta antes de su publicación. Una vez activa, el reclutador gestiona el ciclo de vida (pausa, cierre, reedición).

**Actores**: Reclutador (principal), Hiring Manager (secundario), Job Boards externos (sistema externo).

```mermaid
flowchart LR
    Reclutador(("👤\nReclutador"))
    Manager(("👤\nHiring\nManager"))
    JobBoards[("🌐\nJob Boards\nLinkedIn / Indeed")]

    UC1["Crear oferta\nde empleo"]
    UC2["Definir pipeline\ny etapas"]
    UC3["Configurar criterios\nde scoring IA"]
    UC4["Revisar y aprobar\noferta"]
    UC5["Publicar en\ncanales externos"]
    UC6["Pausar oferta"]
    UC7["Cerrar oferta"]

    Reclutador --> UC1
    Reclutador --> UC2
    Reclutador --> UC3
    Reclutador --> UC5
    Reclutador --> UC6
    Reclutador --> UC7
    Manager --> UC4
    UC1 -->|include| UC2
    UC1 -->|include| UC3
    UC4 -->|extend| UC1
    UC5 --> JobBoards
```

---

### UC2: Evaluación colaborativa en tiempo real

**Descripción**: Durante el proceso de selección, el reclutador y el hiring manager evalúan conjuntamente a los candidatos en tiempo real desde la misma vista. Pueden dejar comentarios estructurados, puntuaciones y notas en el perfil del candidato. El sistema sincroniza las valoraciones al instante y envía notificaciones relevantes para agilizar la toma de decisiones y evitar cuellos de botella. El candidato puede consultar el estado general de su proceso desde su portal.

**Actores**: Reclutador (principal), Hiring Manager (principal), Candidato (pasivo).

```mermaid
flowchart LR
    Reclutador(("👤\nReclutador"))
    Manager(("👤\nHiring\nManager"))
    Candidato(("👤\nCandidato"))

    UC1["Ver perfil\ndel candidato"]
    UC2["Añadir comentario\ny puntuación"]
    UC3["Responder a\ncomentarios"]
    UC4["Mover candidato\nen pipeline"]
    UC5["Recibir notificación\nde nueva evaluación"]
    UC6["Tomar decisión\nadvance / reject"]
    UC7["Consultar estado\nde candidatura"]

    Reclutador --> UC1
    Reclutador --> UC2
    Reclutador --> UC4
    Reclutador --> UC6
    Manager --> UC1
    Manager --> UC2
    Manager --> UC3
    Manager --> UC6
    Candidato --> UC7
    UC2 -->|include| UC5
    UC4 -->|include| UC5
    UC6 -->|extend| UC4
```

---

### UC3: Criba y scoring automático con IA

**Descripción**: Al recibir una nueva candidatura, el sistema de IA procesa automáticamente el CV del candidato: extrae información estructurada (experiencia, habilidades, formación) mediante NLP, calcula un score de adecuación respecto a los criterios de la oferta, y posiciona al candidato en el ranking del pipeline con una explicación en lenguaje natural. El reclutador puede revisar los criterios de scoring, ajustar los pesos de cada dimensión y aprobar o rechazar la criba automática sugerida por la IA.

**Actores**: Sistema IA (principal), Candidato (iniciador), Reclutador (revisor).

```mermaid
flowchart LR
    Candidato(("👤\nCandidato"))
    Reclutador(("👤\nReclutador"))
    SistemaIA(("🤖\nSistema IA"))

    UC1["Enviar candidatura\ny CV"]
    UC2["Parsear CV\nautomáticamente"]
    UC3["Calcular score\nde adecuación"]
    UC4["Generar ranking\nde candidatos"]
    UC5["Notificar resultado\nal reclutador"]
    UC6["Revisar y ajustar\ncriterios de scoring"]
    UC7["Aprobar / rechazar\ncriba automática"]

    Candidato --> UC1
    UC1 -->|desencadena| UC2
    SistemaIA --> UC2
    SistemaIA --> UC3
    SistemaIA --> UC4
    UC2 -->|include| UC3
    UC3 -->|include| UC4
    UC4 --> UC5
    UC5 --> Reclutador
    Reclutador --> UC6
    Reclutador --> UC7
```

---

## 3. Modelo de datos

### Entidades principales

#### User
| Atributo | Tipo |
|---|---|
| id | UUID |
| email | String |
| name | String |
| role | Enum (RECRUITER, MANAGER, ADMIN) |
| company_id | UUID |
| created_at | Timestamp |
| updated_at | Timestamp |

#### Job
| Atributo | Tipo |
|---|---|
| id | UUID |
| title | String |
| description | Text |
| requirements | Text |
| location | String |
| type | Enum (FULL_TIME, PART_TIME, CONTRACT, REMOTE) |
| status | Enum (DRAFT, ACTIVE, PAUSED, CLOSED) |
| pipeline_id | UUID (FK → Pipeline) |
| created_by | UUID (FK → User) |
| company_id | UUID |
| published_at | Timestamp |
| closed_at | Timestamp |
| created_at | Timestamp |

#### Candidate
| Atributo | Tipo |
|---|---|
| id | UUID |
| email | String |
| first_name | String |
| last_name | String |
| phone | String |
| linkedin_url | String |
| cv_url | String |
| cv_parsed | JSON |
| created_at | Timestamp |

#### Application
| Atributo | Tipo |
|---|---|
| id | UUID |
| candidate_id | UUID (FK → Candidate) |
| job_id | UUID (FK → Job) |
| stage_id | UUID (FK → Stage) |
| status | Enum (ACTIVE, REJECTED, WITHDRAWN, HIRED) |
| ai_score | Float |
| source | String |
| applied_at | Timestamp |
| updated_at | Timestamp |

#### Pipeline
| Atributo | Tipo |
|---|---|
| id | UUID |
| name | String |
| company_id | UUID |
| is_default | Boolean |
| created_at | Timestamp |

#### Stage
| Atributo | Tipo |
|---|---|
| id | UUID |
| pipeline_id | UUID (FK → Pipeline) |
| name | String |
| order | Integer |
| type | Enum (SCREENING, INTERVIEW, ASSESSMENT, OFFER, HIRED) |
| created_at | Timestamp |

#### Interview
| Atributo | Tipo |
|---|---|
| id | UUID |
| application_id | UUID (FK → Application) |
| interviewer_id | UUID (FK → User) |
| scheduled_at | Timestamp |
| duration_minutes | Integer |
| type | Enum (PHONE, VIDEO, ONSITE, PANEL) |
| status | Enum (SCHEDULED, COMPLETED, CANCELLED) |
| meeting_url | String |
| notes | Text |
| created_at | Timestamp |

#### AIEvaluation
| Atributo | Tipo |
|---|---|
| id | UUID |
| application_id | UUID (FK → Application) |
| score | Float |
| ranking | Integer |
| skills_match | JSON |
| experience_match | Float |
| education_match | Float |
| summary | Text |
| model_version | String |
| evaluated_at | Timestamp |

### Diagrama ER

```mermaid
erDiagram
    User {
        uuid id PK
        string email
        string name
        enum role
        uuid company_id
        timestamp created_at
        timestamp updated_at
    }

    Job {
        uuid id PK
        string title
        text description
        text requirements
        string location
        enum type
        enum status
        uuid pipeline_id FK
        uuid created_by FK
        uuid company_id
        timestamp published_at
        timestamp closed_at
        timestamp created_at
    }

    Candidate {
        uuid id PK
        string email
        string first_name
        string last_name
        string phone
        string linkedin_url
        string cv_url
        json cv_parsed
        timestamp created_at
    }

    Application {
        uuid id PK
        uuid candidate_id FK
        uuid job_id FK
        uuid stage_id FK
        enum status
        float ai_score
        string source
        timestamp applied_at
        timestamp updated_at
    }

    Pipeline {
        uuid id PK
        string name
        uuid company_id
        boolean is_default
        timestamp created_at
    }

    Stage {
        uuid id PK
        uuid pipeline_id FK
        string name
        int order
        enum type
        timestamp created_at
    }

    Interview {
        uuid id PK
        uuid application_id FK
        uuid interviewer_id FK
        timestamp scheduled_at
        int duration_minutes
        enum type
        enum status
        string meeting_url
        text notes
        timestamp created_at
    }

    AIEvaluation {
        uuid id PK
        uuid application_id FK
        float score
        int ranking
        json skills_match
        float experience_match
        float education_match
        text summary
        string model_version
        timestamp evaluated_at
    }

    User ||--o{ Job : "crea"
    User ||--o{ Interview : "conduce"
    Job }o--|| Pipeline : "usa"
    Pipeline ||--o{ Stage : "contiene"
    Candidate ||--o{ Application : "envía"
    Job ||--o{ Application : "recibe"
    Application }o--|| Stage : "está en"
    Application ||--o{ Interview : "tiene"
    Application ||--o| AIEvaluation : "tiene"
```

---

## 4. Diseño de alto nivel

### Arquitectura de microservicios

LTI adopta una arquitectura de microservicios desacoplados que permite escalar cada componente de forma independiente y evolucionar las capacidades de IA sin afectar al núcleo del sistema.

**API Gateway**: Punto de entrada único para todos los clientes (web, mobile, integraciones externas). Gestiona autenticación JWT, autorización RBAC, rate limiting y routing inteligente hacia los servicios internos.

**ATS Core Service**: Núcleo de la plataforma. Gestiona el CRUD de Jobs, Candidates, Applications, Pipelines y Stages. Contiene la lógica de negocio principal y persiste datos en PostgreSQL. Emite eventos de dominio al message broker cuando ocurren cambios relevantes.

**AI Service**: Servicio independiente de inteligencia artificial. Consume eventos del broker, parsea CVs con NLP, calcula scores de adecuación y genera rankings con explicaciones. Puede escalar horizontalmente en picos de candidaturas.

**Collaboration Service**: Gestiona la colaboración en tiempo real mediante WebSockets. Sincroniza comentarios, notas y evaluaciones entre reclutadores y managers con latencia mínima. Usa Redis como store de sesiones y pub/sub.

**Notification Service**: Gestión centralizada de notificaciones multicanal (email, in-app, Slack, SMS). Consume eventos del message broker y los transforma en notificaciones según las preferencias del usuario y las reglas de negocio.

```mermaid
flowchart TB
    subgraph Clients["Clientes"]
        WebApp["Web App\nReact"]
        Mobile["Mobile App\nReact Native"]
        Ext["Integraciones\nLinkedIn / HRIS"]
    end

    Gateway["🔀 API Gateway\nAuth · Rate Limit · Routing"]

    subgraph Core["Microservicios"]
        direction TB
        ATSCore["📋 ATS Core Service\nJobs · Candidates\nApplications · Pipeline"]
        AIService["🤖 AI Service\nCV Parsing · Scoring\nRanking · NLP"]
        CollabSvc["💬 Collaboration Service\nWebSockets · Real-time\nComentarios · Notas"]
        NotifSvc["🔔 Notification Service\nEmail · In-app · Slack"]
    end

    MQ["📨 Message Broker\nRabbitMQ / Kafka"]

    subgraph DataLayer["Capa de datos"]
        PG[("🐘 PostgreSQL\nATS Core")]
        Mongo[("🍃 MongoDB\nCVs y evaluaciones IA")]
        Redis[("⚡ Redis\nCache · Sessions · Pub/Sub")]
        S3[("☁️ AWS S3\nArchivos CV")]
    end

    WebApp & Mobile & Ext --> Gateway
    Gateway --> ATSCore
    Gateway --> CollabSvc
    ATSCore --> MQ
    MQ --> AIService
    MQ --> NotifSvc
    ATSCore --- PG
    AIService --- Mongo
    AIService --- S3
    CollabSvc --- Redis
```

---

## 5. Diagrama C4 — AI Service

### Nivel 1: Contexto del sistema

```mermaid
C4Context
    title LTI ATS — Diagrama de Contexto (Nivel 1)

    Person(recruiter, "Reclutador", "Gestiona ofertas, pipeline y candidatos en LTI")
    Person(manager, "Hiring Manager", "Evalúa candidatos y toma decisiones de contratación")
    Person(candidate, "Candidato", "Aplica a ofertas, sube CV y hace seguimiento de su proceso")

    System(lti, "LTI ATS", "Plataforma integral de gestión de selección de talento con IA nativa, colaboración en tiempo real y analytics avanzado")

    System_Ext(linkedin, "LinkedIn Jobs / Indeed", "Portales de empleo para publicación de ofertas")
    System_Ext(calendar, "Google Calendar / Outlook", "Sincronización de entrevistas y disponibilidad")
    System_Ext(email_svc, "SendGrid / AWS SES", "Envío de emails transaccionales a candidatos")
    System_Ext(hris, "HRIS (Workday / BambooHR)", "Sistema de RRHH corporativo para sincronizar empleados contratados")

    Rel(recruiter, lti, "Crea ofertas, gestiona pipeline, configura IA, evalúa candidatos")
    Rel(manager, lti, "Revisa candidatos, colabora en evaluaciones, aprueba contrataciones")
    Rel(candidate, lti, "Envía candidatura, sube CV, consulta estado del proceso")
    Rel(lti, linkedin, "Publica ofertas automáticamente", "API REST")
    Rel(lti, calendar, "Sincroniza entrevistas y disponibilidad", "CalDAV / API")
    Rel(lti, email_svc, "Envía notificaciones y comunicaciones", "SMTP / API")
    Rel(lti, hris, "Sincroniza datos de empleados contratados", "API REST")
```

### Nivel 2: Contenedores del AI Service

```mermaid
C4Container
    title LTI ATS — AI Service (Nivel 2: Contenedores)

    Person(recruiter, "Reclutador", "Configura criterios de scoring y revisa resultados IA")

    System_Boundary(ats, "LTI ATS") {
        Container(gateway, "API Gateway", "Kong / Node.js", "Enruta peticiones, gestiona auth y rate limiting")
        Container(ats_core, "ATS Core Service", "Node.js / TypeScript", "Lógica de negocio principal: Jobs, Applications, Pipeline")

        System_Boundary(ai_svc, "AI Service") {
            Container(ai_api, "AI REST API", "FastAPI / Python", "Expone endpoints para scoring, parsing y ranking de candidatos")
            Container(cv_parser, "CV Parser", "Python / spaCy / pdfminer", "Extrae información estructurada de CVs en PDF y DOCX")
            Container(scoring_engine, "Scoring Engine", "Python / scikit-learn", "Calcula score multidimensional candidato-oferta")
            Container(ranking_module, "Ranking Module", "Python", "Genera ranking ordenado con explicaciones en lenguaje natural")
            Container(async_worker, "Async Worker", "Celery / Python", "Procesa tareas pesadas de forma asíncrona en background")
        }
    }

    ContainerDb(mongo, "MongoDB", "NoSQL Document Store", "CVs parseados y evaluaciones IA")
    ContainerDb(redis_q, "Redis", "Cache + Queue", "Cola de tareas Celery y caché de scores")
    Container_Ext(s3, "AWS S3", "Object Storage", "Archivos originales de CVs subidos por candidatos")
    Container_Ext(llm_api, "LLM API (Anthropic Claude)", "External AI API", "NLP avanzado para parsing complejo y generación de explicaciones")

    Rel(recruiter, gateway, "Configura criterios IA", "HTTPS")
    Rel(gateway, ai_api, "Enruta peticiones de IA", "HTTP/REST")
    Rel(ats_core, async_worker, "Publica evento nueva candidatura", "RabbitMQ")
    Rel(ai_api, cv_parser, "Delega parsing de CV")
    Rel(ai_api, scoring_engine, "Solicita cálculo de score")
    Rel(ai_api, ranking_module, "Solicita ranking actualizado")
    Rel(cv_parser, async_worker, "Encola tareas de parsing pesado")
    Rel(scoring_engine, async_worker, "Encola scoring en background")
    Rel(async_worker, s3, "Descarga archivos CV", "AWS SDK")
    Rel(async_worker, mongo, "Persiste evaluaciones y CVs parseados")
    Rel(cv_parser, llm_api, "Llama para NLP avanzado y extracción", "HTTPS/REST")
    Rel(ranking_module, llm_api, "Genera explicaciones en lenguaje natural", "HTTPS/REST")
    Rel(ai_api, redis_q, "Caché de scores y gestión de cola")
```

### Nivel 3: Componentes internos del AI Service

```mermaid
C4Component
    title LTI ATS — AI Service (Nivel 3: Componentes)

    Container_Boundary(scoring, "Scoring Engine") {
        Component(criteria_loader, "Criteria Loader", "Python / Pydantic", "Carga y valida los criterios de scoring definidos por el hiring manager para cada oferta")
        Component(skills_matcher, "Skills Matcher", "Python / NLP", "Compara las habilidades del candidato con las requeridas, usando embeddings semánticos")
        Component(exp_evaluator, "Experience Evaluator", "Python", "Evalúa años de experiencia y relevancia del historial laboral respecto al rol")
        Component(edu_scorer, "Education Scorer", "Python", "Valora el nivel académico y la relevancia de la formación para el puesto")
        Component(score_aggregator, "Score Aggregator", "Python", "Combina sub-scores con pesos configurables y calcula el score final 0-100")
    }

    Container_Boundary(parser, "CV Parser") {
        Component(file_extractor, "File Extractor", "Python / pdfminer / docx2txt", "Extrae texto plano de PDFs y documentos DOCX con normalización de encoding")
        Component(nlp_processor, "NLP Processor", "spaCy / Python", "Identifica entidades nombradas: empresas, cargos, fechas, habilidades técnicas")
        Component(struct_builder, "Structure Builder", "Python / Pydantic", "Construye el JSON estructurado del candidato a partir de las entidades detectadas")
    }

    Container_Boundary(ranking, "Ranking Module") {
        Component(score_normalizer, "Score Normalizer", "Python", "Normaliza scores en escala 0-100 para garantizar comparabilidad entre candidatos")
        Component(rank_calculator, "Rank Calculator", "Python", "Ordena candidatos por score final y calcula posición relativa en el pipeline")
        Component(rank_explainer, "Ranking Explainer", "Python / LLM", "Genera explicación en lenguaje natural del score asignado a cada candidato")
    }

    ContainerDb(mongo_c, "MongoDB", "NoSQL", "Evaluaciones completas y CVs parseados")
    Container_Ext(llm_ext, "LLM API (Claude)", "External", "Soporte para NLP complejo y generación de texto")

    Rel(criteria_loader, skills_matcher, "Provee criterios y pesos de skills")
    Rel(criteria_loader, exp_evaluator, "Provee criterios de experiencia")
    Rel(criteria_loader, edu_scorer, "Provee criterios de educación")
    Rel(skills_matcher, score_aggregator, "Entrega sub-score de habilidades")
    Rel(exp_evaluator, score_aggregator, "Entrega sub-score de experiencia")
    Rel(edu_scorer, score_aggregator, "Entrega sub-score de formación")
    Rel(file_extractor, nlp_processor, "Pasa texto extraído normalizado")
    Rel(nlp_processor, struct_builder, "Pasa entidades detectadas")
    Rel(struct_builder, skills_matcher, "Provee JSON estructurado del candidato")
    Rel(nlp_processor, llm_ext, "Llama LLM para extracción compleja", "HTTPS")
    Rel(score_aggregator, score_normalizer, "Pasa score raw compuesto")
    Rel(score_normalizer, rank_calculator, "Pasa score normalizado")
    Rel(rank_calculator, rank_explainer, "Pasa score y contexto para explicación")
    Rel(rank_explainer, llm_ext, "Genera explicación con LLM", "HTTPS")
    Rel(rank_explainer, mongo_c, "Persiste evaluación completa con explicación")
```
