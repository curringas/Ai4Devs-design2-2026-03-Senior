# 📋 Historias de Usuario — LTI (Linked Talent Intelligence)

> Basadas en el PRD LTI-CMH.md · Abril 2026  
> Metodología: Formato estándar + Criterios BDD + Evaluación INVEST

---

## US-001 · Publicación de Oferta de Empleo Multicanal

**Épica**: Gestión de Ofertas de Empleo  
**Rol**: Reclutador  
**Prioridad**: 🔴 Alta  
**Estimación**: M (5 puntos)

### Historia de Usuario

> **Como** reclutador de LTI,  
> **quiero** crear una oferta de empleo asistida por IA y publicarla simultáneamente en múltiples canales (LinkedIn, Indeed, web corporativa),  
> **para que** pueda atraer candidatos cualificados de forma rápida y centralizada sin tener que gestionar cada portal por separado.

---

### Criterios de Aceptación (BDD)

**Escenario 1 — Creación asistida de oferta**  
- **Dado que** soy un reclutador autenticado en LTI y accedo a "Nueva oferta",  
- **Cuando** introduzco el título del puesto y los requisitos básicos,  
- **Entonces** el sistema me sugiere automáticamente una descripción completa de la oferta en menos de 3 segundos, que puedo editar libremente antes de guardar.

**Escenario 2 — Configuración del pipeline de selección**  
- **Dado que** estoy creando una nueva oferta,  
- **Cuando** selecciono o configuro el pipeline de etapas (Screening → Entrevista → Assessment → Oferta),  
- **Entonces** el sistema guarda el pipeline asociado a la oferta y lo refleja en el tablero kanban al activar la publicación.

**Escenario 3 — Publicación multicanal**  
- **Dado que** la oferta tiene estado DRAFT y he pulsado "Publicar",  
- **Cuando** selecciono los canales de publicación (LinkedIn, Indeed, web propia) y confirmo,  
- **Entonces** la oferta cambia a estado ACTIVE, se publica en todos los canales seleccionados en menos de 30 segundos y recibo una notificación de confirmación con los enlaces generados.

**Escenario 4 — Aprobación por Hiring Manager**  
- **Dado que** la oferta requiere aprobación del hiring manager antes de publicarse,  
- **Cuando** envío la oferta para revisión,  
- **Entonces** el manager recibe una notificación, puede aprobar o solicitar cambios, y solo tras su aprobación se habilita el botón de publicación para el reclutador.

---

### Notas Adicionales

- La creación asistida debe utilizar el LLM (Claude API) configurado en el AI Service del backend.
- Los canales de publicación se gestionan mediante las integraciones configuradas en la cuenta de empresa.
- La oferta en estado DRAFT no es visible para candidatos externos.
- Considerar un campo `expires_at` para cierre automático de la oferta.
- Accesibilidad: el formulario de creación debe ser navegable por teclado (WCAG 2.1 AA).

### Historias Relacionadas

- **US-002**: Criba automática con IA (depende de que la oferta tenga criterios de scoring configurados)
- **US-003**: Evaluación colaborativa (el pipeline creado aquí es el que usan reclutador y manager)

### Evaluación INVEST

| Criterio | ✅/❌ | Justificación |
|---|:---:|---|
| **Independent** | ✅ | Puede desarrollarse sin depender de otras US del backlog |
| **Negotiable** | ✅ | Los canales de publicación y el flujo de aprobación son negociables |
| **Valuable** | ✅ | Reduce horas de trabajo manual y aumenta el alcance de la oferta |
| **Estimable** | ✅ | Alcance claro con integraciones API ya definidas en el PRD |
| **Small** | ✅ | Completable en un sprint con los criterios definidos |
| **Testable** | ✅ | Cada criterio de aceptación es verificable y medible (30s, 3s) |

### Tareas Técnicas

1. `[BE]` Endpoint `POST /api/jobs` — crear oferta con asistencia IA (llamada al AI Service)
2. `[BE]` Endpoint `PATCH /api/jobs/:id/publish` — cambio de estado y disparo de publicación multicanal
3. `[BE]` Integración con LinkedIn Jobs API y Indeed Publisher API
4. `[BE]` Flujo de aprobación: notificación al manager + endpoint `PATCH /api/jobs/:id/approve`
5. `[FE]` Formulario de creación de oferta con campo de sugerencia IA en tiempo real (React)
6. `[FE]` Selector de canales de publicación con estado de integración (conectado/no conectado)
7. `[FE]` Vista de pipeline builder con drag & drop de etapas
8. `[TEST]` Tests E2E del flujo completo: crear → aprobar → publicar → verificar estado ACTIVE

---
---

## US-002 · Criba Automática de Candidatos con Scoring IA

**Épica**: Inteligencia Artificial y Scoring  
**Rol**: Reclutador  
**Prioridad**: 🔴 Alta  
**Estimación**: L (8 puntos)

### Historia de Usuario

> **Como** reclutador de LTI,  
> **quiero** que el sistema procese automáticamente los CVs recibidos, calcule un score de adecuación para cada candidato y genere un ranking explicado en lenguaje natural,  
> **para que** pueda centrarme en evaluar únicamente a los candidatos mejor calificados sin perder tiempo en la criba manual.

---

### Criterios de Aceptación (BDD)

**Escenario 1 — Procesamiento automático del CV**  
- **Dado que** un candidato envía su candidatura con CV en formato PDF o DOCX,  
- **Cuando** la candidatura entra en el sistema,  
- **Entonces** el AI Service parsea el CV automáticamente en background, extrae la información estructurada (experiencia, habilidades, formación) y la almacena en MongoDB en menos de 60 segundos.

**Escenario 2 — Cálculo de score y generación de ranking**  
- **Dado que** el CV ha sido parseado correctamente,  
- **Cuando** el Scoring Engine compara el perfil del candidato con los criterios definidos en la oferta,  
- **Entonces** se genera un score entre 0 y 100 con sub-scores por dimensión (habilidades, experiencia, formación) y el candidato queda posicionado en el ranking del pipeline con una explicación en lenguaje natural de máximo 3 líneas.

**Escenario 3 — Revisión y ajuste de criterios**  
- **Dado que** soy reclutador y accedo al panel de scoring de una oferta activa,  
- **Cuando** modifico los pesos de las dimensiones (ej: aumento peso de habilidades técnicas al 60%),  
- **Entonces** el sistema recalcula los scores de todos los candidatos existentes en la oferta y actualiza el ranking en tiempo real en menos de 10 segundos.

**Escenario 4 — Aprobación o rechazo de criba automática**  
- **Dado que** el sistema ha sugerido mover a un candidato a la siguiente etapa o rechazarlo,  
- **Cuando** reviso la sugerencia con su explicación,  
- **Entonces** puedo aprobar la acción con un click o revertirla manualmente sin que el sistema lo vuelva a sugerir para ese candidato.

---

### Notas Adicionales

- El parsing de CVs usa spaCy para NLP básico y llama a Claude API para extracción compleja (ver arquitectura C4 del PRD).
- El score final se persiste en la entidad `AIEvaluation` del modelo de datos.
- Los criterios de scoring son configurados por el hiring manager al crear la oferta (ver US-001).
- Considerar que el sistema debe funcionar bien con CVs en español e inglés al menos.
- El campo `model_version` en AIEvaluation permite auditar qué versión del modelo generó cada score.

### Historias Relacionadas

- **US-001**: La oferta debe tener criterios de scoring configurados para que esta US funcione
- **US-003**: El score generado aquí es visible en la vista de evaluación colaborativa

### Evaluación INVEST

| Criterio | ✅/❌ | Justificación |
|---|:---:|---|
| **Independent** | ✅ | El AI Service está desacoplado; puede desarrollarse en paralelo al ATS Core |
| **Negotiable** | ✅ | Los modelos de IA, pesos y umbrales son negociables en refinamiento |
| **Valuable** | ✅ | Elimina horas de criba manual y reduce sesgo humano en la selección |
| **Estimable** | ✅ | Los componentes del AI Service están bien definidos en el C4 del PRD |
| **Small** | ⚠️ | L (8 pts) — considerar dividir en US-002a (parsing) y US-002b (scoring/ranking) |
| **Testable** | ✅ | Tiempos de respuesta medibles y scores verificables con datasets de prueba |

### Tareas Técnicas

1. `[AI]` Implementar `CV Parser`: extracción de texto con pdfminer/docx2txt + NLP con spaCy
2. `[AI]` Integración con Claude API para extracción compleja y generación de explicaciones
3. `[AI]` Implementar `Scoring Engine`: Skills Matcher con embeddings + Experience Evaluator + Education Scorer
4. `[AI]` Implementar `Score Aggregator` con pesos configurables y normalización 0-100
5. `[AI]` Implementar `Ranking Module`: rank_calculator + rank_explainer con LLM
6. `[BE]` Worker asíncrono (Celery) que se dispara con el evento `candidatura.recibida` de RabbitMQ
7. `[BE]` Endpoint `PATCH /api/jobs/:id/scoring-criteria` — actualizar pesos y disparar recálculo
8. `[BE]` Endpoint `POST /api/applications/:id/screening-decision` — aprobar/rechazar criba IA
9. `[FE]` Panel de ranking con scores, sub-scores y explicaciones en lenguaje natural
10. `[FE]` Configurador de pesos de scoring con sliders y preview de impacto en tiempo real
11. `[TEST]` Tests de accuracy del scoring con dataset de CVs anonimizados (F1 score > 0.80)

---
---

## US-003 · Evaluación Colaborativa en Tiempo Real Reclutador-Manager

**Épica**: Colaboración y Evaluación  
**Rol**: Reclutador y Hiring Manager  
**Prioridad**: 🔴 Alta  
**Estimación**: M (5 puntos)

### Historia de Usuario

> **Como** hiring manager de LTI,  
> **quiero** poder ver el perfil de un candidato al mismo tiempo que el reclutador, dejar comentarios y puntuaciones que ambos veamos al instante,  
> **para que** podamos tomar decisiones de avance o rechazo de forma ágil y alineada sin necesidad de reuniones o intercambios de emails.

---

### Criterios de Aceptación (BDD)

**Escenario 1 — Visualización compartida del perfil**  
- **Dado que** soy hiring manager y el reclutador me ha compartido el enlace de un candidato,  
- **Cuando** accedo al perfil desde mi sesión,  
- **Entonces** veo el CV estructurado, el score IA con sus dimensiones y los comentarios previos del reclutador en tiempo real, sin necesidad de recargar la página.

**Escenario 2 — Comentarios y puntuaciones sincronizados**  
- **Dado que** reclutador y manager estamos viendo el mismo perfil de candidato,  
- **Cuando** el reclutador añade un comentario o una puntuación (1-5 estrellas),  
- **Entonces** el comentario aparece en la vista del manager en menos de 500ms sin recargar la página, con el nombre del autor y la marca de tiempo.

**Escenario 3 — Notificaciones de nueva evaluación**  
- **Dado que** no estoy actualmente viendo el perfil del candidato,  
- **Cuando** el reclutador añade una nota urgente o solicita mi valoración,  
- **Entonces** recibo una notificación in-app y un email opcional con un enlace directo al perfil del candidato para que pueda responder.

**Escenario 4 — Toma de decisión consensuada**  
- **Dado que** ambos hemos dejado nuestras valoraciones en el perfil,  
- **Cuando** el reclutador activa la acción "Tomar decisión" y selecciona Avanzar o Rechazar,  
- **Entonces** el candidato se mueve a la siguiente etapa del pipeline (o se marca como REJECTED), ambos recibimos confirmación y el candidato recibe una notificación automática de su nuevo estado.

---

### Notas Adicionales

- La sincronización en tiempo real se implementa con WebSockets gestionados por el Collaboration Service (Redis Pub/Sub).
- Los comentarios deben soportar texto enriquecido básico (negrita, listas) y @menciones entre miembros del equipo.
- Se debe mantener un historial inmutable de todas las evaluaciones para auditoría.
- Considerar control de concurrencia: si ambos editan a la vez, usar modelo "last write wins" o bloqueo optimista.
- Accesibilidad: las notificaciones en tiempo real deben ser accesibles para lectores de pantalla (ARIA live regions).

### Historias Relacionadas

- **US-002**: El score IA calculado se muestra en esta vista de evaluación colaborativa
- **US-004**: La decisión tomada aquí actualiza el estado visible para el candidato en su portal

### Evaluación INVEST

| Criterio | ✅/❌ | Justificación |
|---|:---:|---|
| **Independent** | ✅ | El Collaboration Service es independiente del ATS Core y del AI Service |
| **Negotiable** | ✅ | El sistema de puntuación (1-5, thumbs, texto libre) es negociable |
| **Valuable** | ✅ | Elimina el cuello de botella más frecuente en reclutamiento: la falta de alineación |
| **Estimable** | ✅ | Patrón WebSocket bien conocido; Redis Pub/Sub está definido en la arquitectura |
| **Small** | ✅ | Completable en un sprint; las notificaciones pueden ser una US separada si hace falta |
| **Testable** | ✅ | Latencia medible (<500ms), sincronización verificable con tests de integración |

### Tareas Técnicas

1. `[BE]` Implementar WebSocket server en Collaboration Service (Socket.io o ws nativo)
2. `[BE]` Canal Redis Pub/Sub por `application_id` para broadcasting de eventos de evaluación
3. `[BE]` Endpoint `POST /api/applications/:id/evaluations` — guardar comentario/puntuación
4. `[BE]` Endpoint `GET /api/applications/:id/evaluations` — historial de evaluaciones
5. `[BE]` Lógica de notificaciones: evento → Notification Service → email + in-app
6. `[BE]` Endpoint `PATCH /api/applications/:id/stage` — mover candidato en el pipeline
7. `[FE]` Vista de perfil colaborativo con panel de comentarios en tiempo real (React + Socket.io)
8. `[FE]` Indicador de presencia: "María está viendo este perfil ahora" (awareness de usuario)
9. `[FE]` Sistema de puntuación con animaciones de confirmación y states optimistas
10. `[FE]` Componente de notificaciones in-app con ARIA live regions
11. `[TEST]` Tests de carga WebSocket: 50 usuarios concurrentes en el mismo canal sin degradación

---
---

## US-004 · Seguimiento de Candidatura por el Candidato

**Épica**: Portal del Candidato  
**Rol**: Candidato  
**Prioridad**: 🟡 Media  
**Estimación**: S (3 puntos)

### Historia de Usuario

> **Como** candidato que ha enviado una solicitud a través de LTI,  
> **quiero** poder consultar en cualquier momento el estado actual de mi candidatura y recibir notificaciones de los cambios relevantes,  
> **para que** pueda estar informado del progreso del proceso de selección sin necesidad de contactar directamente con el reclutador.

---

### Criterios de Aceptación (BDD)

**Escenario 1 — Acceso al portal del candidato**  
- **Dado que** he enviado una candidatura y recibido el email de confirmación con mi enlace personalizado,  
- **Cuando** accedo al portal del candidato con mi email y el token de acceso,  
- **Entonces** veo un resumen con el puesto al que apliqué, la empresa, la fecha de candidatura y el estado actual en el pipeline (ej: "En revisión", "Entrevista pendiente", "Proceso cerrado").

**Escenario 2 — Visualización del estado en el pipeline**  
- **Dado que** estoy en mi portal de candidato,  
- **Cuando** consulto el estado de mi candidatura,  
- **Entonces** veo una representación visual de las etapas del proceso con mi posición actual destacada, sin revelar información sensible como mi score IA o los comentarios internos del equipo.

**Escenario 3 — Notificación de cambio de estado**  
- **Dado que** el reclutador ha avanzado mi candidatura a la etapa de entrevista,  
- **Cuando** se actualiza mi estado en el pipeline,  
- **Entonces** recibo un email automático en menos de 5 minutos informando del cambio, con el nombre de la etapa actual y, si aplica, las instrucciones para la siguiente acción (ej: enlace para seleccionar horario de entrevista).

**Escenario 4 — Notificación de cierre del proceso**  
- **Dado que** mi candidatura ha sido marcada como REJECTED o el proceso ha finalizado,  
- **Cuando** se actualiza el estado,  
- **Entonces** recibo un email de agradecimiento personalizado con el nombre del puesto y la empresa, y mi portal muestra el estado final "Proceso finalizado" sin detalles adicionales que puedan generar confusión.

---

### Notas Adicionales

- El acceso al portal es mediante token de un solo uso enviado por email (magic link), sin necesidad de registro con contraseña.
- El portal NO debe mostrar el score IA, el ranking ni los comentarios internos del equipo (información confidencial).
- El diseño del portal debe ser responsive y funcionar correctamente en móvil (experiencia candidato es mayoritariamente mobile).
- El email de notificación se envía a través del Notification Service usando SendGrid o AWS SES (según configuración del PRD).
- Considerar multiidioma: el portal debe soportar al menos español e inglés según el idioma de la oferta.

### Historias Relacionadas

- **US-001**: La oferta publicada genera el portal del candidato al recibir candidaturas
- **US-003**: Las decisiones tomadas en la evaluación colaborativa disparan las notificaciones al candidato

### Evaluación INVEST

| Criterio | ✅/❌ | Justificación |
|---|:---:|---|
| **Independent** | ✅ | El portal puede desarrollarse como una SPA independiente del backoffice |
| **Negotiable** | ✅ | El nivel de detalle visible (etapas, fechas, mensajes) es negociable con producto |
| **Valuable** | ✅ | Mejora la experiencia del candidato y reduce consultas repetitivas al reclutador |
| **Estimable** | ✅ | Alcance acotado: solo lectura del estado + notificaciones por email |
| **Small** | ✅ | S (3 pts) — completable en una semana con un desarrollador full-stack |
| **Testable** | ✅ | Criterios medibles: tiempo de notificación (<5 min), información visible definida |

### Tareas Técnicas

1. `[BE]` Generación de magic link token al crear candidatura (`POST /api/applications/:id/portal-token`)
2. `[BE]` Endpoint público `GET /api/portal/:token` — devuelve estado de candidatura (sin datos sensibles)
3. `[BE]` Configuración en Notification Service: trigger `application.stage_changed` → email al candidato
4. `[BE]` Templates de email: bienvenida, cambio de etapa, proceso finalizado (rechazo y contratación)
5. `[FE]` Portal del candidato: SPA ligera con vista de estado del pipeline (React o HTML estático)
6. `[FE]` Componente visual de progreso de etapas (stepper horizontal/vertical responsive)
7. `[FE]` Página de "proceso finalizado" con mensaje personalizable por empresa
8. `[TEST]` Tests de seguridad: verificar que el token no expone score IA ni comentarios internos
9. `[TEST]` Test de entrega de email: verificar recepción en menos de 5 minutos tras cambio de estado

---

## Resumen del Backlog

| ID | Título | Rol | Épica | Prioridad | Estimación |
|---|---|---|---|:---:|:---:|
| US-001 | Publicación de oferta multicanal | Reclutador | Gestión de Ofertas | 🔴 Alta | M (5 pts) |
| US-002 | Criba automática con scoring IA | Reclutador | IA y Scoring | 🔴 Alta | L (8 pts) |
| US-003 | Evaluación colaborativa en tiempo real | Reclutador + Manager | Colaboración | 🔴 Alta | M (5 pts) |
| US-004 | Seguimiento de candidatura | Candidato | Portal Candidato | 🟡 Media | S (3 pts) |

**Total estimado MVP**: 21 puntos de historia

---

*Generado para el proyecto LTI — Linked Talent Intelligence · Abril 2026*
