# Prompts utilizados — LTI-CMH (Curro Martinez)

Documentación de los prompts usados para generar cada sección del documento `LTI-CMH.md`.

---

## 1. Descripción del software LTI

**Prompt usado:**

```
Eres un product manager senior con experiencia en HR-tech. Necesito que diseñes el software LTI, un ATS (Applicant Tracking System) de nueva generación para una startup.

Define:
1. Qué es LTI y su propuesta de valor diferencial
2. Ventajas competitivas frente a Greenhouse, Workday, Lever y Teamtailor en formato tabla Markdown comparativa con columnas para cada competidor
3. Las 8 funciones principales del sistema, explicadas brevemente
4. Un Lean Canvas completo en formato tabla Markdown con los 9 bloques: Problema, Segmento de clientes, Propuesta de valor única, Solución, Canales, Fuentes de ingresos, Estructura de costes, Métricas clave y Ventaja injusta

Las diferenciaciones clave de LTI deben ser: IA para scoring automático de candidatos, colaboración en tiempo real entre reclutadores y managers, UX moderna tipo kanban y accesibilidad para startups. Responde en español.
```

---

## 2. Casos de uso principales

**Prompt usado:**

```
Para el ATS LTI, describe 3 casos de uso principales con el siguiente formato para cada uno:
- Título y descripción detallada del flujo (mínimo 100 palabras)
- Actores involucrados (principal, secundario, sistemas externos)
- Diagrama en Mermaid usando flowchart LR que represente el caso de uso con actores (nodos circulares con emoji 👤) y casos de uso (nodos rectangulares), incluyendo relaciones include y extend donde corresponda

Los 3 casos de uso son:
1. UC1: Publicación y gestión de oferta de empleo (reclutador crea, configura pipeline, configura criterios IA, publica multicanal, manager aprueba)
2. UC2: Evaluación colaborativa en tiempo real (reclutador y manager evalúan simultáneamente con comentarios y puntuaciones sincronizadas, candidato consulta estado)
3. UC3: Criba y scoring automático con IA (candidato envía CV, IA parsea, calcula score, genera ranking, reclutador revisa)

Todos los diagramas Mermaid deben ser válidos y renderizables en GitHub. Responde en español.
```

---

## 3. Modelo de datos

**Prompt usado:**

```
Diseña el modelo de datos completo para el ATS LTI con las siguientes entidades: Job, Candidate, Application, Interview, User, Pipeline, Stage y AIEvaluation.

Para cada entidad incluye:
- Tabla Markdown con todos los atributos: nombre del atributo, tipo de dato (UUID, String, Text, Integer, Float, Boolean, JSON, Timestamp, Enum) y si es FK indicar la entidad referenciada
- Para los campos Enum indica los valores posibles entre paréntesis

Después genera un diagrama erDiagram en Mermaid con:
- Todas las entidades y sus atributos (incluyendo PK y FK)
- Todas las relaciones entre entidades con cardinalidad correcta (||--o{, }o--||, ||--o|)
- Etiquetas descriptivas en español en cada relación

Las relaciones principales son: User crea Jobs, User conduce Interviews, Job usa Pipeline, Pipeline contiene Stages, Candidate envía Applications, Job recibe Applications, Application está en Stage, Application tiene Interviews, Application tiene AIEvaluation (0 o 1).

El diagrama debe ser válido y renderizable en GitHub. Responde en español.
```

---

## 4. Diseño de alto nivel

**Prompt usado:**

```
Diseña la arquitectura de microservicios del ATS LTI. El sistema debe tener los siguientes servicios:
- API Gateway: autenticación JWT, rate limiting, routing
- ATS Core Service: lógica de negocio principal, Jobs/Candidates/Applications/Pipeline, PostgreSQL
- AI Service: parsing de CVs con NLP, scoring, ranking, MongoDB + S3
- Collaboration Service: WebSockets para tiempo real, comentarios/notas, Redis
- Notification Service: email/in-app/Slack, consume eventos del message broker

Para cada servicio explica en 2-3 frases su responsabilidad y tecnología principal.

Genera un diagrama Mermaid flowchart TB que muestre:
- Un bloque de clientes (Web App React, Mobile App React Native, Integraciones externas)
- El API Gateway como punto de entrada
- Los 4 microservicios internos en un subgraph
- Un Message Broker (RabbitMQ/Kafka)
- Una capa de datos con PostgreSQL, MongoDB, Redis y S3
- Flechas que muestren el flujo de comunicación entre componentes

Usa emojis en los nodos para mayor legibilidad. El diagrama debe ser válido en GitHub Mermaid. Responde en español.
```

---

## 5. Diagrama C4 — AI Service

**Prompt usado (Nivel 1 — Contexto):**

```
Genera el diagrama C4 de Nivel 1 (Context) para el sistema LTI ATS completo usando la sintaxis C4Context de Mermaid.

Incluye:
- 3 personas: Reclutador, Hiring Manager, Candidato con descripción de su rol
- El sistema central LTI ATS con descripción completa
- 4 sistemas externos: LinkedIn Jobs/Indeed, Google Calendar/Outlook, SendGrid/AWS SES, HRIS (Workday/BambooHR)
- Relaciones con etiquetas descriptivas en español indicando cómo cada actor/sistema se relaciona con LTI, incluyendo el protocolo donde aplique (API REST, SMTP, CalDAV)

El diagrama debe usar la sintaxis oficial C4Context de Mermaid y ser válido en GitHub. Responde en español.
```

**Prompt usado (Nivel 2 — Contenedores):**

```
Genera el diagrama C4 de Nivel 2 (Container) enfocado en el AI Service del sistema LTI ATS usando la sintaxis C4Container de Mermaid.

El AI Service debe estar dentro de un System_Boundary y contener estos contenedores:
- AI REST API (FastAPI/Python)
- CV Parser (Python/spaCy/pdfminer)
- Scoring Engine (Python/scikit-learn)
- Ranking Module (Python)
- Async Worker (Celery/Python)

Añade también el contexto externo al AI Service dentro del ATS:
- API Gateway y ATS Core Service (como contexto del sistema mayor)
- Bases de datos: MongoDB, Redis
- Sistemas externos: AWS S3, LLM API (Anthropic Claude)

Incluye relaciones con etiquetas descriptivas en español y protocolos de comunicación. El diagrama debe usar C4Container válido en GitHub Mermaid. Responde en español.
```

**Prompt usado (Nivel 3 — Componentes):**

```
Genera el diagrama C4 de Nivel 3 (Component) para los componentes internos del AI Service del ATS LTI usando la sintaxis C4Component de Mermaid.

Muestra los componentes internos de 3 contenedores:

Scoring Engine:
- Criteria Loader (Python/Pydantic): carga criterios del hiring manager
- Skills Matcher (Python/NLP): compara habilidades con embeddings semánticos
- Experience Evaluator (Python): evalúa historial laboral
- Education Scorer (Python): valora formación académica
- Score Aggregator (Python): combina sub-scores con pesos configurables

CV Parser:
- File Extractor (Python/pdfminer): extrae texto de PDF/DOCX
- NLP Processor (spaCy/Python): identifica entidades nombradas
- Structure Builder (Python/Pydantic): construye JSON estructurado

Ranking Module:
- Score Normalizer (Python): normaliza a escala 0-100
- Rank Calculator (Python): ordena y calcula posición relativa
- Ranking Explainer (Python/LLM): genera explicaciones en lenguaje natural

Añade MongoDB como base de datos y la LLM API (Claude) como sistema externo. Incluye todas las relaciones entre componentes con etiquetas descriptivas en español. El diagrama debe ser C4Component válido en GitHub Mermaid. Responde en español.
```
