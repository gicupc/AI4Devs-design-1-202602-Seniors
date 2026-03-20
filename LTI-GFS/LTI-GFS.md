# LTI — Applicant Tracking System del Futuro

**Autor:** GFS  
**Fecha:** Marzo 2026  
**Versión:** 1.0

---

## 1. Descripción del Software, Valor Añadido y Ventajas Competitivas

### ¿Qué es LTI?

LTI es un **ATS (Applicant Tracking System) de nueva generación** diseñado para startups y empresas en crecimiento que necesitan contratar talento de forma ágil, eficiente y colaborativa. A diferencia de los ATS tradicionales —pesados, poco intuitivos y reactivos—, LTI pone la inteligencia artificial en el centro del proceso de selección, reduciendo drásticamente el tiempo de contratación y mejorando la experiencia tanto de reclutadores como de candidatos.

### Valor Añadido

| Dimensión | Propuesta de valor |
|---|---|
| **Eficiencia** | Automatización del 70% de las tareas repetitivas (cribado, scheduling, notificaciones) |
| **Colaboración** | Workspace compartido en tiempo real para reclutadores y hiring managers |
| **Inteligencia** | IA que puntúa CVs, sugiere candidatos y predice el fit cultural |
| **Experiencia** | Portal de candidato moderno, comunicación transparente y feedback automatizado |
| **Integración** | API-first: conecta con LinkedIn, Slack, Google Meet, Outlook, nóminas y ERPs |

### Ventajas Competitivas frente a la Competencia

- **vs. Workday / SAP SuccessFactors**: Mucho más ligero, asequible y con UX moderna. Sin meses de implementación.
- **vs. Greenhouse / Lever**: IA nativa integrada desde el primer día, no como add-on de pago.
- **vs. Breezy HR / Teamtailor**: Colaboración en tiempo real real (no asíncrona) y analytics predictivos.
- **Diferenciador clave**: Motor de IA explicable — el reclutador siempre sabe *por qué* la IA recomienda o descarta un candidato.

---

## 2. Funciones Principales

### 2.1 Gestión de Ofertas de Empleo
Creación, edición y publicación de vacantes en múltiples canales (LinkedIn, Indeed, web corporativa, etc.) desde un único panel. Plantillas inteligentes con sugerencias de IA para redactar JDs más inclusivas y atractivas.

### 2.2 Pipeline de Selección Visual (Kanban)
Tablero Kanban personalizable con etapas configurables por proceso (Screening → Entrevista técnica → Cultural fit → Oferta). Drag & drop de candidatos, comentarios en tiempo real y visibilidad total para todo el equipo.

### 2.3 Cribado Automático con IA
El motor de IA analiza CVs, los puntúa según criterios definidos por el equipo y genera un ranking explicado. Detecta sesgos en el proceso y sugiere ajustes para promover la diversidad.

### 2.4 Agenda y Coordinación de Entrevistas
Sincronización con calendarios (Google, Outlook), propuesta automática de slots disponibles, confirmaciones y recordatorios automáticos. Integración con Zoom/Meet para entrevistas remotas.

### 2.5 Evaluación Colaborativa
Scorecards compartidas donde reclutadores y managers puntúan al candidato tras cada fase. Historial de feedback unificado, evitando silos de información en emails o WhatsApp.

### 2.6 Comunicación Automatizada con Candidatos
Secuencias de emails y SMS automáticos según el estado del candidato. El candidato tiene un portal propio donde puede ver el estado de su candidatura en tiempo real.

### 2.7 Analytics e Informes
Dashboard con KPIs clave: time-to-hire, cost-per-hire, tasa de conversión por etapa, fuentes de candidatos más efectivas, diversidad del pipeline. Alertas proactivas cuando un proceso se estanca.

### 2.8 Integraciones y API
API REST documentada para integraciones custom. Conectores nativos con LinkedIn Recruiter, Slack, Google Workspace, Microsoft 365, y sistemas de nóminas.

---

## 3. Lean Canvas

```
╔══════════════════════════════════════════════════════════════════════════════════════════════════╗
║                                    LEAN CANVAS — LTI ATS                                        ║
╠══════════════════╦═══════════════════════════╦═══════════════════╦══════════════════════════════╣
║  PROBLEMA        ║  SOLUCIÓN                 ║  PROP. ÚNICA      ║  VENTAJA ESPECIAL            ║
║                  ║                           ║  DE VALOR         ║                              ║
║ 1. ATS actuales  ║ 1. IA de cribado y        ║                   ║ Motor IA explicable          ║
║ son lentos,      ║ ranking automático        ║  El primer ATS    ║ (no black-box)               ║
║ costosos y poco  ║                           ║  con IA explicable║                              ║
║ colaborativos    ║ 2. Workspace              ║  y colaboración   ║ Equipo fundador con          ║
║                  ║ colaborativo en           ║  en tiempo real   ║ experiencia en RRHH          ║
║ 2. Colaboración  ║ tiempo real               ║  para equipos de  ║ + ML                         ║
║ entre HR y       ║                           ║  selección        ║                              ║
║ managers via     ║ 3. Automatización         ║                   ║                              ║
║ email/excel      ║ de comunicaciones         ║                   ║                              ║
║                  ║                           ║                   ║                              ║
║ 3. Candidatos    ║ 4. Portal del             ║                   ║                              ║
║ sin visibilidad  ║ candidato                 ║                   ║                              ║
║ de su proceso    ║ transparente              ║                   ║                              ║
╠══════════════════╬═══════════════════════════╩═══════════════════╩══════════════════════════════╣
║  SEGMENTOS       ║  MÉTRICAS CLAVE                               ║  CANALES                     ║
║  DE CLIENTES     ║                                               ║                              ║
║                  ║ - Time-to-hire                                ║ - Marketing de contenido     ║
║ Primario:        ║ - Nº vacantes activas gestionadas             ║   (blog RRHH, LinkedIn)      ║
║ Startups y       ║ - Tasa de activación (trial → paid)           ║                              ║
║ scale-ups        ║ - NPS reclutadores                            ║ - Partnerships con           ║
║ (50-500 emp.)    ║ - NPS candidatos                              ║   consultoras RRHH           ║
║                  ║ - Churn mensual                               ║                              ║
║ Secundario:      ║ - ARR / MRR                                   ║ - Ventas directas B2B        ║
║ Depts. RRHH de   ║                                               ║ - Marketplace integraciones  ║
║ medianas empresas║                                               ║   (LinkedIn, Slack)          ║
╠══════════════════╩═══════════════════════════════════════════════╩══════════════════════════════╣
║  ESTRUCTURA DE COSTES                          ║  FUENTES DE INGRESOS                           ║
║                                                ║                                                ║
║ - Infraestructura cloud (AWS/GCP)              ║ - SaaS por suscripción mensual/anual            ║
║ - Desarrollo y mantenimiento del producto      ║   · Starter: hasta 5 vacantes activas          ║
║ - Entrenamiento y operación modelos IA         ║   · Growth: hasta 25 vacantes                  ║
║ - Soporte al cliente                           ║   · Enterprise: ilimitado + SLA                ║
║ - Marketing y ventas                           ║ - Add-ons: módulo de videoentrevista IA        ║
║                                                ║ - Implementación/onboarding para Enterprise    ║
╚════════════════════════════════════════════════╩════════════════════════════════════════════════╝
```

---

## 4. Casos de Uso Principales

### Caso de Uso 1: Publicación de Oferta con Asistencia IA

**Actor principal:** Reclutador  
**Actores secundarios:** Hiring Manager, Sistema IA, Plataformas externas (LinkedIn, Indeed)

**Descripción:** El reclutador crea una nueva oferta de empleo con ayuda de la IA, que sugiere la redacción, detecta lenguaje sesgado y la publica automáticamente en múltiples canales.

**Flujo principal:**
1. El reclutador accede al módulo de vacantes y crea una nueva oferta.
2. Introduce el título del puesto y los requisitos básicos.
3. La IA genera un borrador completo de la Job Description.
4. La IA analiza el texto y señala posibles sesgos de género/edad/origen.
5. El reclutador revisa, ajusta y aprueba la oferta.
6. El hiring manager recibe notificación para validar la oferta.
7. Una vez aprobada, el sistema publica en los canales seleccionados.
8. El sistema confirma publicación y activa el pipeline de recepción de candidatos.

```
@startuml
left to right direction
skinparam packageStyle rectangle
skinparam actorStyle awesome

actor "Reclutador" as R
actor "Hiring Manager" as HM
actor "Sistema IA" as IA
actor "LinkedIn/Indeed" as EXT

rectangle "LTI — Publicación de Oferta" {
  usecase "Crear nueva vacante" as UC1
  usecase "Redactar Job Description" as UC2
  usecase "Analizar sesgos en JD" as UC3
  usecase "Revisar y aprobar oferta" as UC4
  usecase "Validar oferta" as UC5
  usecase "Publicar en canales externos" as UC6
  usecase "Activar pipeline de candidatos" as UC7
}

R --> UC1
R --> UC4
R ..> UC2 : <<include>>
UC2 ..> UC3 : <<include>>
UC4 ..> UC5 : <<include>>
HM --> UC5
UC4 ..> UC6 : <<extend>>
UC6 --> EXT
UC6 ..> UC7 : <<include>>
IA --> UC2
IA --> UC3
@enduml
```

---

### Caso de Uso 2: Cribado Automático y Gestión del Pipeline

**Actor principal:** Reclutador  
**Actores secundarios:** Sistema IA, Candidato

**Descripción:** Cuando llegan candidaturas a una vacante, la IA las analiza, puntúa y organiza automáticamente. El reclutador revisa el ranking y mueve candidatos por las etapas del pipeline.

**Flujo principal:**
1. El candidato envía su candidatura (CV + formulario).
2. El sistema acusa recibo automáticamente al candidato.
3. La IA extrae y estructura la información del CV.
4. La IA puntúa al candidato (0-100) según criterios de la vacante.
5. La IA genera un resumen explicado de fortalezas y debilidades.
6. El candidato aparece en el pipeline en la etapa "Nuevos".
7. El reclutador revisa el ranking y los resúmenes generados por IA.
8. El reclutador arrastra candidatos a "Preseleccionados" o "Descartados".
9. Los candidatos descartados reciben notificación automática y constructiva.

```
@startuml
left to right direction
skinparam packageStyle rectangle
skinparam actorStyle awesome

actor "Candidato" as C
actor "Reclutador" as R
actor "Sistema IA" as IA

rectangle "LTI — Cribado y Pipeline" {
  usecase "Enviar candidatura" as UC1
  usecase "Recibir confirmación" as UC2
  usecase "Analizar y puntuar CV" as UC3
  usecase "Generar resumen explicado" as UC4
  usecase "Revisar ranking de candidatos" as UC5
  usecase "Gestionar pipeline (Kanban)" as UC6
  usecase "Enviar notificación de estado" as UC7
}

C --> UC1
UC1 ..> UC2 : <<include>>
UC1 ..> UC3 : <<include>>
UC3 ..> UC4 : <<include>>
R --> UC5
R --> UC6
UC6 ..> UC7 : <<extend>>
IA --> UC3
IA --> UC4
C --> UC2
C --> UC7
@enduml
```

---

### Caso de Uso 3: Coordinación de Entrevistas y Evaluación Colaborativa

**Actor principal:** Reclutador  
**Actores secundarios:** Hiring Manager, Candidato, Sistema de Calendario

**Descripción:** Una vez preseleccionado un candidato, el sistema coordina la agenda de la entrevista y facilita la evaluación colaborativa entre todos los intervinientes.

**Flujo principal:**
1. El reclutador marca un candidato como "Listo para entrevistar".
2. El sistema consulta la disponibilidad del reclutador y del hiring manager.
3. El sistema propone 3 slots horarios al candidato.
4. El candidato elige su slot preferido.
5. El sistema crea el evento en los calendarios de todos los participantes.
6. Se genera automáticamente el enlace de videollamada.
7. Se envían recordatorios 24h y 1h antes a todos los participantes.
8. Tras la entrevista, reclutador y manager completan su scorecard.
9. El sistema consolida las evaluaciones y calcula puntuación global.
10. El reclutador decide el avance o descarte del candidato.

```
@startuml
left to right direction
skinparam packageStyle rectangle
skinparam actorStyle awesome

actor "Reclutador" as R
actor "Hiring Manager" as HM
actor "Candidato" as C
actor "Google Calendar\n/ Outlook" as CAL

rectangle "LTI — Entrevistas y Evaluación" {
  usecase "Marcar candidato para entrevista" as UC1
  usecase "Consultar disponibilidades" as UC2
  usecase "Proponer slots al candidato" as UC3
  usecase "Confirmar slot preferido" as UC4
  usecase "Crear evento en calendarios" as UC5
  usecase "Enviar recordatorios" as UC6
  usecase "Completar scorecard" as UC7
  usecase "Consolidar evaluaciones" as UC8
  usecase "Decidir avance/descarte" as UC9
}

R --> UC1
UC1 ..> UC2 : <<include>>
UC2 --> CAL
UC2 ..> UC3 : <<include>>
C --> UC4
UC4 ..> UC5 : <<include>>
UC5 --> CAL
UC5 ..> UC6 : <<extend>>
R --> UC7
HM --> UC7
UC7 ..> UC8 : <<include>>
R --> UC9
@enduml
```

---

## 5. Modelo de Datos

### Entidades y Atributos

```
╔══════════════════════════════╗
║         COMPANY              ║
╠══════════════════════════════╣
║ id            UUID  PK       ║
║ name          VARCHAR(200)   ║
║ slug          VARCHAR(100)   ║
║ plan          ENUM(starter,  ║
║               growth,        ║
║               enterprise)    ║
║ logo_url      VARCHAR(500)   ║
║ created_at    TIMESTAMP      ║
║ updated_at    TIMESTAMP      ║
╚══════════════════════════════╝

╔══════════════════════════════╗
║           USER               ║
╠══════════════════════════════╣
║ id            UUID  PK       ║
║ company_id    UUID  FK       ║
║ email         VARCHAR(200)   ║
║ full_name     VARCHAR(200)   ║
║ role          ENUM(admin,    ║
║               recruiter,     ║
║               hiring_manager)║
║ avatar_url    VARCHAR(500)   ║
║ is_active     BOOLEAN        ║
║ created_at    TIMESTAMP      ║
╚══════════════════════════════╝

╔══════════════════════════════╗
║           JOB                ║
╠══════════════════════════════╣
║ id            UUID  PK       ║
║ company_id    UUID  FK       ║
║ created_by    UUID  FK→User  ║
║ title         VARCHAR(200)   ║
║ description   TEXT           ║
║ department    VARCHAR(100)   ║
║ location      VARCHAR(200)   ║
║ remote_type   ENUM(onsite,   ║
║               remote,hybrid) ║
║ salary_min    DECIMAL(10,2)  ║
║ salary_max    DECIMAL(10,2)  ║
║ status        ENUM(draft,    ║
║               published,     ║
║               paused,closed) ║
║ published_at  TIMESTAMP      ║
║ closed_at     TIMESTAMP      ║
║ created_at    TIMESTAMP      ║
╚══════════════════════════════╝

╔══════════════════════════════╗
║       JOB_CHANNEL            ║
╠══════════════════════════════╣
║ id            UUID  PK       ║
║ job_id        UUID  FK       ║
║ channel       ENUM(linkedin, ║
║               indeed,website,║
║               infojobs,other)║
║ published_at  TIMESTAMP      ║
║ url           VARCHAR(500)   ║
╚══════════════════════════════╝

╔══════════════════════════════╗
║        PIPELINE_STAGE        ║
╠══════════════════════════════╣
║ id            UUID  PK       ║
║ job_id        UUID  FK       ║
║ name          VARCHAR(100)   ║
║ order         INTEGER        ║
║ stage_type    ENUM(new,      ║
║               screening,     ║
║               interview,     ║
║               offer,hired,   ║
║               rejected)      ║
╚══════════════════════════════╝

╔══════════════════════════════╗
║         CANDIDATE            ║
╠══════════════════════════════╣
║ id            UUID  PK       ║
║ email         VARCHAR(200)   ║
║ full_name     VARCHAR(200)   ║
║ phone         VARCHAR(30)    ║
║ linkedin_url  VARCHAR(500)   ║
║ portfolio_url VARCHAR(500)   ║
║ location      VARCHAR(200)   ║
║ created_at    TIMESTAMP      ║
╚══════════════════════════════╝

╔══════════════════════════════╗
║        APPLICATION           ║
╠══════════════════════════════╣
║ id            UUID  PK       ║
║ job_id        UUID  FK       ║
║ candidate_id  UUID  FK       ║
║ stage_id      UUID  FK       ║
║ cv_url        VARCHAR(500)   ║
║ cover_letter  TEXT           ║
║ source        ENUM(linkedin, ║
║               indeed,direct, ║
║               referral,other)║
║ ai_score      DECIMAL(5,2)   ║
║ ai_summary    TEXT           ║
║ status        ENUM(active,   ║
║               hired,rejected)║
║ applied_at    TIMESTAMP      ║
║ updated_at    TIMESTAMP      ║
╚══════════════════════════════╝

╔══════════════════════════════╗
║          INTERVIEW           ║
╠══════════════════════════════╣
║ id            UUID  PK       ║
║ application_id UUID  FK      ║
║ scheduled_at  TIMESTAMP      ║
║ duration_min  INTEGER        ║
║ type          ENUM(phone,    ║
║               video,onsite)  ║
║ meeting_url   VARCHAR(500)   ║
║ status        ENUM(scheduled,║
║               completed,     ║
║               cancelled,     ║
║               noshow)        ║
║ created_by    UUID  FK→User  ║
╚══════════════════════════════╝

╔══════════════════════════════╗
║     INTERVIEW_PARTICIPANT    ║
╠══════════════════════════════╣
║ id            UUID  PK       ║
║ interview_id  UUID  FK       ║
║ user_id       UUID  FK       ║
║ confirmed     BOOLEAN        ║
╚══════════════════════════════╝

╔══════════════════════════════╗
║          SCORECARD           ║
╠══════════════════════════════╣
║ id            UUID  PK       ║
║ interview_id  UUID  FK       ║
║ evaluator_id  UUID  FK→User  ║
║ overall_score INTEGER(1-5)   ║
║ technical     INTEGER(1-5)   ║
║ communication INTEGER(1-5)   ║
║ cultural_fit  INTEGER(1-5)   ║
║ notes         TEXT           ║
║ recommendation ENUM(strong_  ║
║               yes,yes,no,    ║
║               strong_no)     ║
║ submitted_at  TIMESTAMP      ║
╚══════════════════════════════╝

╔══════════════════════════════╗
║          COMMENT             ║
╠══════════════════════════════╣
║ id            UUID  PK       ║
║ application_id UUID  FK      ║
║ author_id     UUID  FK→User  ║
║ body          TEXT           ║
║ is_private    BOOLEAN        ║
║ created_at    TIMESTAMP      ║
╚══════════════════════════════╝

╔══════════════════════════════╗
║        NOTIFICATION          ║
╠══════════════════════════════╣
║ id            UUID  PK       ║
║ recipient_id  UUID  FK→User  ║
║ type          VARCHAR(100)   ║
║ payload       JSONB          ║
║ read_at       TIMESTAMP      ║
║ created_at    TIMESTAMP      ║
╚══════════════════════════════╝
```

### Diagrama de Relaciones (ERD)

```
COMPANY ||--o{ USER : "tiene"
COMPANY ||--o{ JOB : "publica"
JOB ||--o{ JOB_CHANNEL : "se publica en"
JOB ||--o{ PIPELINE_STAGE : "define etapas"
JOB ||--o{ APPLICATION : "recibe"
CANDIDATE ||--o{ APPLICATION : "realiza"
APPLICATION }o--|| PIPELINE_STAGE : "está en"
APPLICATION ||--o{ INTERVIEW : "genera"
APPLICATION ||--o{ COMMENT : "tiene"
INTERVIEW ||--o{ INTERVIEW_PARTICIPANT : "incluye"
INTERVIEW ||--o{ SCORECARD : "es evaluada por"
USER ||--o{ SCORECARD : "rellena"
USER ||--o{ COMMENT : "escribe"
USER ||--o{ NOTIFICATION : "recibe"
```

---

## 6. Diseño del Sistema a Alto Nivel

### Descripción

LTI se construye como una **aplicación web SaaS multi-tenant** con arquitectura de **microservicios desacoplados**, comunicados mediante una API Gateway central y un bus de eventos asíncronos. Esta arquitectura permite escalar independientemente cada componente según demanda, y facilita el desarrollo en paralelo por equipos distintos.

#### Capas del sistema

**1. Frontend (SPA)**  
Aplicación React (TypeScript) servida desde CDN. Comunicación con el backend exclusivamente via API REST + WebSockets para funcionalidades en tiempo real (comentarios, cambios de estado en el pipeline).

**2. API Gateway**  
Punto de entrada único para todas las peticiones del frontend y APIs externas. Gestiona autenticación (JWT/OAuth2), rate limiting, routing a microservicios y logging centralizado.

**3. Microservicios Core**

| Servicio | Responsabilidad |
|---|---|
| **Auth Service** | Registro, login, SSO, gestión de roles y permisos |
| **Jobs Service** | CRUD de vacantes, publicación en canales externos |
| **Applications Service** | Recepción de candidaturas, gestión del pipeline |
| **AI Service** | Análisis de CVs, scoring, detección de sesgos, sugerencias |
| **Interview Service** | Agendado, coordinación de calendarios, recordatorios |
| **Notification Service** | Emails, SMS, notificaciones in-app (push) |
| **Analytics Service** | KPIs, dashboards, informes exportables |

**4. Event Bus (Apache Kafka)**  
Desacopla los servicios. Por ejemplo, cuando llega una nueva candidatura, el Applications Service publica un evento que consumen en paralelo el AI Service (para el scoring) y el Notification Service (para confirmar recepción al candidato).

**5. Almacenamiento**  
- **PostgreSQL**: base de datos relacional principal por servicio (patrón Database-per-Service).
- **Redis**: caché de sesiones, rate limiting y datos de alta frecuencia de lectura.
- **S3-compatible**: almacenamiento de CVs, logos, adjuntos.
- **Elasticsearch**: búsqueda full-text de candidatos y vacantes.

**6. Integraciones externas**  
Conectores hacia LinkedIn, Indeed, Google Calendar, Microsoft Outlook, Zoom/Meet, y futuros ERPs via webhooks y API REST.

### Diagrama de Alto Nivel

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              USUARIOS                                        │
│          [Reclutador]    [Hiring Manager]    [Candidato]                     │
└──────────────────────────────────┬──────────────────────────────────────────┘
                                   │ HTTPS
┌──────────────────────────────────▼──────────────────────────────────────────┐
│                         CDN / Load Balancer                                  │
└──────────────────────────────────┬──────────────────────────────────────────┘
                                   │
┌──────────────────────────────────▼──────────────────────────────────────────┐
│                    FRONTEND — React SPA (TypeScript)                         │
│           REST API calls + WebSocket (tiempo real)                           │
└──────────────────────────────────┬──────────────────────────────────────────┘
                                   │
┌──────────────────────────────────▼──────────────────────────────────────────┐
│                    API GATEWAY (Auth · Rate Limit · Routing)                 │
└────┬──────────┬─────────────┬────────────┬──────────┬───────────────────────┘
     │          │             │            │          │
  ┌──▼──┐  ┌───▼───┐  ┌──────▼──┐  ┌─────▼──┐  ┌───▼─────┐
  │Auth │  │ Jobs  │  │  Apps   │  │Interv. │  │Analytics│
  │Svc  │  │  Svc  │  │   Svc   │  │  Svc   │  │  Svc    │
  └──┬──┘  └───┬───┘  └──────┬──┘  └─────┬──┘  └───┬─────┘
     │          │             │            │          │
     └──────────┴─────────────┴─────────┬──┴──────────┘
                                         │
                        ┌────────────────▼───────────────────┐
                        │     EVENT BUS (Apache Kafka)        │
                        └───────────┬────────────┬────────────┘
                                    │            │
                              ┌─────▼──┐   ┌────▼────────┐
                              │  AI    │   │Notification │
                              │  Svc   │   │    Svc      │
                              └─────┬──┘   └────┬────────┘
                                    │            │
               ┌────────────────────┼────────────┼──────────────┐
               │  ALMACENAMIENTO    │            │              │
               │  ┌──────────┐  ┌──▼───┐  ┌────▼──┐  ┌──────┐ │
               │  │PostgreSQL│  │Redis │  │  S3   │  │Elastic│ │
               │  └──────────┘  └──────┘  └───────┘  │search│ │
               │                                       └──────┘ │
               └───────────────────────────────────────────────┘
                                    │
               ┌────────────────────▼───────────────────────────┐
               │           INTEGRACIONES EXTERNAS               │
               │  LinkedIn · Indeed · Google Cal · Zoom · ERPs  │
               └────────────────────────────────────────────────┘
```

---

## 7. Diagrama C4 — AI Service (Profundidad en Componentes)

El componente elegido para el análisis en profundidad es el **AI Service**, por ser el diferenciador más relevante de LTI frente a la competencia.

### Nivel 1 — Contexto del Sistema

```
┌─────────────────────────────────────────────────────────────────┐
│                      SISTEMA LTI ATS                            │
│                                                                 │
│  [Reclutador] ──► usa ──► [LTI Platform] ◄── envía candidatura ─┤
│  [Candidato]                                                     │
│                                                                 │
│  LTI Platform ──► delega análisis ──► [AI Service]              │
│  AI Service ──► llama ──► [OpenAI / LLM externo]               │
└─────────────────────────────────────────────────────────────────┘
```

### Nivel 2 — Contenedores del AI Service

```
┌────────────────────────────────────────────────────────────────────┐
│                         AI SERVICE                                  │
│                                                                     │
│  ┌──────────────┐    ┌──────────────────┐    ┌──────────────────┐  │
│  │  REST API    │───►│  Task Queue      │───►│  Worker Pool     │  │
│  │  (FastAPI)   │    │  (Celery+Redis)  │    │  (Async workers) │  │
│  └──────────────┘    └──────────────────┘    └────────┬─────────┘  │
│                                                        │            │
│  ┌──────────────┐    ┌──────────────────┐    ┌────────▼─────────┐  │
│  │  Results DB  │◄───│  Model Registry  │◄───│  Pipeline        │  │
│  │  (Postgres)  │    │  (MLflow)        │    │  Orchestrator    │  │
│  └──────────────┘    └──────────────────┘    └──────────────────┘  │
│                                                                     │
│  ──► emite eventos ──► [Kafka]                                      │
│  ──► llama ──► [OpenAI API / Embedding Model]                       │
└────────────────────────────────────────────────────────────────────┘
```

### Nivel 3 — Componentes del AI Service

```
┌──────────────────────────────────────────────────────────────────────────┐
│                    AI SERVICE — COMPONENTES INTERNOS                      │
│                                                                           │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │                      Pipeline Orchestrator                           │ │
│  │                                                                      │ │
│  │  ┌──────────────┐  ┌──────────────┐  ┌────────────────────────────┐ │ │
│  │  │  CV Parser   │  │  Embeddings  │  │   JD Matcher               │ │ │
│  │  │  Component   │  │  Generator   │  │   Component                │ │ │
│  │  │              │  │              │  │                            │ │ │
│  │  │ · Extrae     │  │ · Convierte  │  │ · Compara vectores CV/JD  │ │ │
│  │  │   texto PDF  │  │   texto en   │  │ · Calcula similarity score│ │ │
│  │  │ · Normaliza  │  │   vectores   │  │ · Genera ranking          │ │ │
│  │  │   estructura │  │   semánticos │  │                           │ │ │
│  │  └──────┬───────┘  └──────┬───────┘  └──────────────┬────────────┘ │ │
│  │         │                 │                           │              │ │
│  │  ┌──────▼───────────────────────────────────────────▼────────────┐ │ │
│  │  │                    Score & Explain Engine                       │ │ │
│  │  │                                                                 │ │ │
│  │  │  · Agrega puntuaciones parciales (skills, experiencia, etc.)   │ │ │
│  │  │  · Llama al LLM para generar resumen en lenguaje natural        │ │ │
│  │  │  · Produce score final (0-100) + explicación estructurada       │ │ │
│  │  └────────────────────────────────────┬────────────────────────────┘ │ │
│  │                                        │                              │ │
│  │  ┌─────────────────────────────────────▼──────────────────────────┐  │ │
│  │  │                     Bias Detection Module                       │  │ │
│  │  │                                                                  │  │ │
│  │  │  · Analiza JDs en busca de lenguaje excluyente                  │  │ │
│  │  │  · Verifica distribución demográfica del pipeline               │  │ │
│  │  │  · Genera alertas y sugerencias de mejora                       │  │ │
│  │  └────────────────────────────────────────────────────────────────┘  │ │
│  └──────────────────────────────────────────────────────────────────────┘ │
│                                                                            │
│  ──► CV Parser ──► [S3: almacenamiento de CVs]                            │
│  ──► Embeddings Generator ──► [OpenAI Embeddings API]                     │
│  ──► Score & Explain ──► [OpenAI GPT-4o API]                              │
│  ──► Resultados ──► [PostgreSQL AI Results DB]                            │
│  ──► Eventos ──► [Kafka: ai.scoring.completed]                            │
└──────────────────────────────────────────────────────────────────────────┘
```

### Nivel 4 — Detalle: Score & Explain Engine

```
┌──────────────────────────────────────────────────────────────────────┐
│                    Score & Explain Engine — Código                    │
│                                                                       │
│  Entrada:                                                             │
│    · cv_vector: float[]        (embedding del CV)                    │
│    · jd_vector: float[]        (embedding de la JD)                  │
│    · cv_structured: dict       (skills, años exp, titulación)        │
│    · jd_requirements: dict     (must-have, nice-to-have)             │
│                                                                       │
│  Proceso:                                                             │
│    1. similarity_score = cosine_similarity(cv_vector, jd_vector)     │
│    2. hard_match_score = check_must_have_requirements()              │
│    3. soft_match_score = check_nice_to_have_requirements()           │
│    4. final_score = (sim*0.4 + hard*0.4 + soft*0.2) * 100           │
│    5. explanation = call_llm(prompt_template, cv, jd, scores)        │
│                                                                       │
│  Salida:                                                              │
│    · score: float              (0.0 – 100.0)                         │
│    · strengths: string[]       (generado por LLM)                    │
│    · gaps: string[]            (generado por LLM)                    │
│    · recommendation: enum      (strong_yes | yes | maybe | no)       │
│    · explanation_md: string    (resumen en Markdown para UI)         │
└──────────────────────────────────────────────────────────────────────┘
```

---

*Documento generado con asistencia de IA (Claude, Anthropic) — Práctica AI4Devs Design*
