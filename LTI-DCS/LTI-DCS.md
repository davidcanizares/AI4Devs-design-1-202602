# LTI — ATS para Recruiters Independientes

## Descripción

LTI es un Applicant Tracking System (ATS) diseñado específicamente para recruiters independientes en Europa, enfocado en maximizar la eficiencia operativa, reducir tareas manuales y mejorar la calidad del proceso de selección.

El sistema se posiciona como una herramienta ligera, rápida de implementar y centrada en el flujo real de trabajo del recruiter, eliminando la complejidad innecesaria presente en soluciones orientadas a grandes corporaciones.

## Propuesta de Valor

- Optimización del tiempo del recruiter mediante automatización de tareas repetitivas
- Gestión centralizada de candidatos y procesos
- Adaptación al contexto europeo (cumplimiento normativo y privacidad)
- Experiencia de uso simple y orientada a productividad individual

## Funcionalidades Principales (MVP)

### 1. Gestión de candidatos
- Base de datos centralizada
- Historial de interacciones
- Etiquetado y categorización

### 2. Gestión de procesos de selección
- Creación de vacantes
- Pipeline configurable (etapas del proceso)
- Seguimiento del estado de candidatos

### 3. Automatización básica
- Envío de comunicaciones estándar
- Recordatorios de seguimiento

### 4. Búsqueda y filtrado
- Filtros avanzados por atributos
- Búsqueda rápida en base de datos

### 5. Gestión documental
- Almacenamiento de CVs
- Asociación de documentos a candidatos

## Ventajas Competitivas

- **Especialización en recruiters independientes**: evita sobrecarga funcional innecesaria
- **Simplicidad operativa**: menor curva de aprendizaje frente a ATS tradicionales
- **Enfoque en productividad individual**: optimización del flujo de trabajo real
- **Cumplimiento europeo (GDPR)** integrado desde el diseño

## Lean Canvas

### Problema
- Herramientas ATS complejas y sobredimensionadas
- Alto tiempo dedicado a tareas administrativas
- Falta de herramientas adaptadas a recruiters independientes

### Segmentos de Clientes
- Recruiters freelance
- Consultores de selección independientes

### Propuesta de Valor Única
ATS ligero, eficiente y diseñado específicamente para recruiters independientes en Europa

### Soluciones
- Gestión centralizada de candidatos
- Pipeline de selección simplificado
- Automatización de tareas básicas

### Canales
- Marketing digital (SEO, contenido)
- Redes profesionales (LinkedIn)
- Recomendaciones

### Fuentes de Ingresos
- Suscripción mensual SaaS

### Estructura de Costes
- Desarrollo de software
- Infraestructura cloud
- Marketing y adquisición de usuarios
- Soporte

### Métricas Clave
- Número de usuarios activos
- Retención de usuarios
- Tiempo medio de gestión por proceso

### Ventaja Competitiva
- Enfoque nicho (recruiters independientes)
- Simplicidad frente a soluciones complejas
- Adaptación a normativa europea


# Caso de Uso 1 — Gestión completa de un proceso de selección (end-to-end)

## Descripción
Permite al recruiter gestionar de forma integral un proceso de selección desde la creación de la vacante hasta el cierre, centralizando candidatos, evaluaciones y comunicaciones dentro de un único flujo operativo.

## Actores
- Recruiter independiente (actor principal)
- Candidato (actor secundario)

## Precondiciones
- El recruiter tiene acceso a LTI
- Existe una necesidad de cubrir una vacante

## Flujo principal
1. El recruiter crea una nueva vacante
2. Define las etapas del proceso (pipeline)
3. Añade candidatos (manual o importación)
4. Asigna candidatos a la vacante
5. Evalúa candidatos y los mueve entre etapas
6. Registra feedback y notas
7. Se comunica con candidatos (emails, seguimiento)
8. Selecciona candidato final
9. Cierra la vacante

## Flujos alternativos
- Rechazo de candidato en cualquier fase
- Reapertura de vacante
- Incorporación de nuevos candidatos en fases avanzadas

## Postcondiciones
- Vacante cerrada (cubierta o cancelada)
- Historial completo del proceso registrado
- Base de datos de candidatos actualizada

---

## Diagrama (PlantUML)

```plantuml
@startuml
actor Recruiter
participant LTI
database DB
actor Candidato

Recruiter -> LTI : Crear vacante
LTI -> DB : Guardar vacante

Recruiter -> LTI : Definir pipeline
LTI -> DB : Guardar etapas

Recruiter -> LTI : Añadir candidato
LTI -> DB : Guardar candidato

Recruiter -> LTI : Asignar candidato a vacante
LTI -> DB : Relacionar candidato-vacante

loop Evaluación
    Recruiter -> LTI : Evaluar candidato
    LTI -> DB : Guardar feedback
    Recruiter -> LTI : Mover de etapa
    LTI -> DB : Actualizar estado
end

Recruiter -> LTI : Enviar comunicación
LTI -> Candidato : Email / mensaje

alt Candidato seleccionado
    Recruiter -> LTI : Seleccionar candidato
    LTI -> DB : Marcar como seleccionado
    Recruiter -> LTI : Cerrar vacante
    LTI -> DB : Actualizar estado vacante
else No seleccionado
    Recruiter -> LTI : Rechazar candidato
    LTI -> DB : Actualizar estado candidato
end
@enduml
```

---

## Diagrama (mermaid)
```mermaid
sequenceDiagram
    participant R as Recruiter
    participant LTI
    participant DB as Base de datos
    participant C as Candidato

    R->>LTI: Crear vacante
    LTI->>DB: Guardar vacante

    R->>LTI: Definir pipeline
    LTI->>DB: Guardar etapas

    R->>LTI: Añadir candidato
    LTI->>DB: Guardar candidato

    R->>LTI: Asignar candidato a vacante
    LTI->>DB: Relacionar candidato-vacante

    loop Evaluación
        R->>LTI: Evaluar candidato
        LTI->>DB: Guardar feedback
        R->>LTI: Mover de etapa
        LTI->>DB: Actualizar estado
    end

    R->>LTI: Enviar comunicación
    LTI->>C: Email / mensaje

    alt Candidato seleccionado
        R->>LTI: Seleccionar candidato
        LTI->>DB: Marcar como seleccionado
        R->>LTI: Cerrar vacante
        LTI->>DB: Actualizar estado vacante
    else No seleccionado
        R->>LTI: Rechazar candidato
        LTI->>DB: Actualizar estado candidato
    end
```

# Caso de Uso 2 — Construcción y explotación de base de talento (Talent Pool)

## Descripción
Permite al recruiter construir una base de datos reutilizable de candidatos y explotarla de forma eficiente para cubrir nuevas vacantes, reduciendo la dependencia de sourcing desde cero.

## Actores
- Recruiter independiente (actor principal)
- Candidato (actor secundario)

## Precondiciones
- El recruiter tiene acceso a LTI
- Existe al menos un candidato potencial o histórico

## Flujo principal
1. El recruiter importa o crea un candidato (CV, LinkedIn, manual)
2. El sistema almacena la información estructurada
3. El recruiter etiqueta y clasifica al candidato
4. El recruiter añade notas y contexto
5. Se almacena en la base de talento (talent pool)
6. El recruiter realiza una búsqueda cuando surge una nueva vacante
7. Filtra candidatos por criterios (skills, experiencia, tags)
8. Selecciona candidatos relevantes
9. Asigna candidatos a una nueva vacante

## Flujos alternativos
- Actualización de información del candidato
- Eliminación o anonimización (GDPR)
- Detección de duplicados

## Postcondiciones
- Base de talento enriquecida
- Candidatos reutilizados en nuevos procesos
- Reducción del tiempo de sourcing

---

## Diagrama (PlantUML)

```plantuml
@startuml
actor Recruiter
participant LTI
database DB

Recruiter -> LTI : Importar/crear candidato
LTI -> DB : Guardar candidato

Recruiter -> LTI : Etiquetar candidato
LTI -> DB : Guardar tags

Recruiter -> LTI : Añadir notas
LTI -> DB : Guardar notas

Recruiter -> LTI : Buscar candidatos
LTI -> DB : Consultar candidatos
LTI --> Recruiter : Resultados filtrados

Recruiter -> LTI : Seleccionar candidatos
Recruiter -> LTI : Asignar a vacante
LTI -> DB : Relacionar con vacante

opt GDPR
    Recruiter -> LTI : Eliminar/anonimizar candidato
    LTI -> DB : Anonimizar datos
end
@enduml
```

---

## Diagrama (Mermaid)

```mermaid
sequenceDiagram
    participant R as Recruiter
    participant LTI
    participant DB as Base de datos

    R->>LTI: Importar/crear candidato
    LTI->>DB: Guardar candidato

    R->>LTI: Etiquetar candidato
    LTI->>DB: Guardar tags

    R->>LTI: Añadir notas
    LTI->>DB: Guardar notas

    R->>LTI: Buscar candidatos
    LTI->>DB: Consultar candidatos

    LTI-->>R: Resultados filtrados

    R->>LTI: Seleccionar candidatos
    R->>LTI: Asignar a vacante
    LTI->>DB: Relacionar con vacante

    opt GDPR
        R->>LTI: Eliminar/anonimizar candidato
        LTI->>DB: Anonimizar datos
    end
```

# Caso de Uso 3 — Seguimiento y automatización de comunicaciones

## Descripción
Permite al recruiter automatizar y gestionar las comunicaciones con candidatos, reduciendo tareas manuales y asegurando consistencia en el proceso.

## Actores
- Recruiter independiente (actor principal)
- Candidato (actor secundario)

## Precondiciones
- El recruiter tiene acceso a LTI
- Existe al menos un candidato en proceso
- Existen o pueden crearse plantillas de comunicación

## Flujo principal
1. El recruiter crea o selecciona una plantilla de comunicación
2. Programa o ejecuta el envío de un mensaje
3. El sistema envía la comunicación al candidato
4. El candidato recibe y puede responder
5. El sistema registra la interacción
6. El sistema genera recordatorios de seguimiento
7. El recruiter realiza acciones de seguimiento (follow-up)

## Flujos alternativos
- Envío manual sin plantilla
- No respuesta del candidato
- Error en envío (reintento)
- Cancelación de comunicaciones programadas

## Postcondiciones
- Historial de comunicaciones registrado
- Interacciones asociadas al candidato
- Seguimientos realizados o pendientes

---

## Diagrama de Secuencia (PlantUML)

```plantuml
@startuml
actor Recruiter
participant LTI
database DB
actor Candidato

Recruiter -> LTI : Crear plantilla de comunicación
LTI -> DB : Guardar plantilla

Recruiter -> LTI : Programar comunicación
LTI -> DB : Guardar evento

LTI -> Candidato : Enviar mensaje automático

Candidato -> LTI : Responder mensaje
LTI -> DB : Registrar interacción

opt Seguimiento
    LTI -> Recruiter : Recordatorio
    Recruiter -> LTI : Enviar follow-up
    LTI -> Candidato : Mensaje de seguimiento
end
@enduml
```

---

## Diagrama de Secuencia (Mermaid)

```mermaid
sequenceDiagram
    participant R as Recruiter
    participant LTI
    participant DB
    participant C as Candidato

    R->>LTI: Crear plantilla
    LTI->>DB: Guardar plantilla

    R->>LTI: Programar comunicación
    LTI->>DB: Guardar evento

    LTI->>C: Enviar mensaje automático

    C->>LTI: Responder
    LTI->>DB: Registrar interacción

    opt Seguimiento
        LTI-->>R: Recordatorio
        R->>LTI: Enviar follow-up
        LTI->>C: Mensaje seguimiento
    end
```

# Modelo de Datos

## Descripción general

El modelo de datos está diseñado para soportar un ATS core orientado a recruiters independientes, priorizando:
- Simplicidad operativa
- Trazabilidad de procesos
- Reutilización de candidatos (talent pool)
- Cumplimiento GDPR (anonimización)

Se basa en un enfoque relacional con separación clara entre:
- Entidades de dominio (Candidate, Job, Application)
- Entidades de soporte (Notes, Communications, Tags)

---

## Entidades principales

### 1. Recruiter
- id: UUID
- name: string
- email: string
- created_at: datetime

---

### 2. Candidate
- id: UUID
- first_name: string
- last_name: string
- email: string
- phone: string
- linkedin_url: string
- status: enum (active, archived, anonymized)
- created_at: datetime

---

### 3. Job (Vacante)
- id: UUID
- title: string
- description: text
- status: enum (open, closed, draft)
- created_at: datetime

---

### 4. Application
(Relación entre Candidate y Job)

- id: UUID
- candidate_id: UUID (FK)
- job_id: UUID (FK)
- stage: string
- status: enum (active, rejected, hired)
- created_at: datetime
- updated_at: datetime

---

### 5. PipelineStage
- id: UUID
- job_id: UUID (FK)
- name: string
- order: integer

---

### 6. Note
- id: UUID
- candidate_id: UUID (FK)
- content: text
- created_at: datetime

---

### 7. Communication
- id: UUID
- candidate_id: UUID (FK)
- type: enum (email, message)
- content: text
- status: enum (sent, failed, scheduled)
- scheduled_at: datetime
- created_at: datetime

---

### 8. Tag
- id: UUID
- name: string

---

### 9. CandidateTag
(Relación N:M)

- candidate_id: UUID (FK)
- tag_id: UUID (FK)

---

## Relaciones clave

- Recruiter 1:N Job  
- Job 1:N PipelineStage  
- Candidate N:M Job (vía Application)  
- Candidate 1:N Note  
- Candidate 1:N Communication  
- Candidate N:M Tag  

---

## Diagrama ER (Mermaid)

```mermaid
erDiagram

    RECRUITER ||--o{ JOB : creates
    JOB ||--o{ PIPELINE_STAGE : has
    JOB ||--o{ APPLICATION : includes
    CANDIDATE ||--o{ APPLICATION : applies

    CANDIDATE ||--o{ NOTE : has
    CANDIDATE ||--o{ COMMUNICATION : receives

    CANDIDATE ||--o{ CANDIDATE_TAG : tagged
    TAG ||--o{ CANDIDATE_TAG : used_in

    RECRUITER {
        UUID id
        string name
        string email
        datetime created_at
    }

    CANDIDATE {
        UUID id
        string first_name
        string last_name
        string email
        string phone
        string linkedin_url
        string status
        datetime created_at
    }

    JOB {
        UUID id
        string title
        text description
        string status
        datetime created_at
    }

    APPLICATION {
        UUID id
        UUID candidate_id
        UUID job_id
        string stage
        string status
        datetime created_at
        datetime updated_at
    }

    PIPELINE_STAGE {
        UUID id
        UUID job_id
        string name
        int order
    }

    NOTE {
        UUID id
        UUID candidate_id
        text content
        datetime created_at
    }

    COMMUNICATION {
        UUID id
        UUID candidate_id
        string type
        text content
        string status
        datetime scheduled_at
        datetime created_at
    }

    TAG {
        UUID id
        string name
    }

    CANDIDATE_TAG {
        UUID candidate_id
        UUID tag_id
    }
```

# Arquitectura de Alto Nivel (ATS SaaS)

## Descripción

Arquitectura diseñada para un ATS SaaS orientado a recruiters independientes en Europa. 
Se prioriza:
- Simplicidad inicial (modular monolith)
- Escalabilidad progresiva
- Cumplimiento GDPR
- Separación clara de responsabilidades

El sistema sigue un enfoque **modular monolith + servicios desacoplados para tareas asíncronas**.

---

## Componentes principales

### 1. Frontend (Web App)
- SPA (React / Vue)
- Consumo de API REST
- Gestión de estado (candidatos, procesos, comunicaciones)

---

### 2. API Backend (Core)
- Punto de entrada principal
- Autenticación y autorización
- Orquestación de lógica de negocio
- Exposición de endpoints REST

Módulos internos:
- Candidate Management
- Job Management
- Application Pipeline
- Communication Service
- Tagging & Search

---

### 3. Base de Datos
- Relacional (PostgreSQL)
- Modelo normalizado (candidates, jobs, applications…)
- Soporte para auditoría y GDPR (soft delete / anonymization)

---

### 4. Sistema de colas (Async Processing)
- Procesamiento asíncrono:
  - Envío de emails
  - Recordatorios
  - Jobs programados
- Ej: Redis / RabbitMQ

---

### 5. Worker / Job Processor
- Ejecuta tareas en background
- Retries + idempotencia
- Gestión de eventos (MessageSent, MessageFailed)

---

### 6. Servicio de Email
- Integración externa (SMTP / API tipo SendGrid)
- Abstracción desde backend

---

### 7. Sistema de almacenamiento
- Ficheros (CVs)
- Ej: S3 compatible

---

### 8. Sistema de autenticación
- JWT / OAuth2
- Multi-tenant (por recruiter)

---

## Decisiones clave de arquitectura

- **Modular Monolith inicial**: evita sobreingeniería
- **Separación sync vs async**: comunicaciones fuera del request cycle
- **Preparado para escalar a microservicios**: boundaries definidos
- **Event-driven parcial**: solo en comunicaciones (alto impacto)

---

## Diagrama de Arquitectura (Mermaid)

```mermaid
flowchart LR

    subgraph Frontend
        UI[Web App SPA]
    end

    subgraph Backend
        API[API Backend]
        CORE[Core Modules]
    end

    subgraph Data
        DB[(PostgreSQL)]
        STORAGE[(File Storage)]
    end

    subgraph Async
        QUEUE[Queue]
        WORKER[Worker]
    end

    subgraph External
        EMAIL[Email Service]
    end

    UI --> API
    API --> CORE
    CORE --> DB
    CORE --> STORAGE

    CORE --> QUEUE
    QUEUE --> WORKER
    WORKER --> EMAIL

    WORKER --> DB
```

---

## Evolución futura

- Separar Communication Service como microservicio
- Introducir Event Bus (Kafka)
- Añadir búsqueda avanzada (ElasticSearch)
- API pública para integraciones
- Multi-tenant avanzado (organizations)

# Arquitectura C4

## Nivel 1 — Contexto (System Context)

```mermaid
flowchart LR
    User[Recruiter independiente]
    LTI[LTI ATS]
    Email[Servicio Email externo]
    Storage[Almacenamiento de ficheros]

    User --> LTI
    LTI --> Email
    LTI --> Storage
```

---

## Nivel 2 — Contenedores (Container Diagram)

```mermaid
flowchart LR
    User[Recruiter]

    subgraph LTI
        FE[Frontend SPA]
        API[API Backend]
        DB[(PostgreSQL)]
        Queue[Queue]
        Worker[Worker]
    end

    Email[Email Service]
    Storage[File Storage]

    User --> FE
    FE --> API
    API --> DB
    API --> Queue
    Queue --> Worker
    Worker --> DB
    Worker --> Email
    API --> Storage
```

---

## Nivel 3 — Componentes (API Backend)

```mermaid
flowchart LR

    subgraph API Backend

        Auth[Auth Module]
        Candidate[Candidate Module]
        Job[Job Module]
        Application[Application Module]
        Pipeline[Pipeline Module]
        Communication[Communication Module]
        Tagging[Tagging Module]
        Search[Search Module]

    end

    DB[(PostgreSQL)]
    Queue[Queue]

    Auth --> DB
    Candidate --> DB
    Job --> DB
    Application --> DB
    Pipeline --> DB
    Tagging --> DB

    Communication --> Queue
    Communication --> DB

    Search --> DB
```

---

## Notas de diseño

- Separación clara por dominios (quasi bounded contexts)
- Communication desacoplado (async-first)
- API actúa como orquestador central
- Preparado para extraer microservicios sin romper contratos
