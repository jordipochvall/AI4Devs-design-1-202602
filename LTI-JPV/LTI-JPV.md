# LTI - El Sistema de Seguimiento de Candidatos con IA Nativa

---

## 1. Descripcion del Producto

### 1.1 Vision General

**LTI** (Leading Talent Intelligence) es un Sistema de Seguimiento de Candidatos (ATS) de nueva generacion con inteligencia artificial en su nucleo. Reimagina el flujo de contratacion en torno a tres pilares: **automatizacion inteligente**, **colaboracion en tiempo real** y **toma de decisiones basada en datos**.

El flujo principal comienza cuando un reclutador **crea un puesto** con preguntas deal-breaker y lo **publica simultaneamente** en multiples portales de empleo y redes sociales. Al llegar las candidaturas, una **criba rapida** filtra automaticamente por criterios clave (salario, modalidad, disponibilidad) antes de invertir en analisis. Los candidatos que superan la criba pasan al **cribado IA**, donde el sistema **parsea los CVs, puntua y clasifica** automaticamente. Reclutadores y hiring managers **evaluan de forma colaborativa** en tiempo real mediante scorecards estructurados. Los candidatos aprobados pasan a la fase de **entrevistas**, donde el sistema coordina disponibilidades y programa reuniones automaticamente. Finalmente, se gestiona la **oferta y contratacion**, con trazabilidad completa en cada etapa del proceso.

### 1.2 Valor Anadido

| Dimension | ATS Tradicional | LTI |
|---|---|---|
| **Criba Deal-Breaker** | Candidatos incompatibles avanzan hasta fases finales, perdiendo tiempo de ambas partes | Preguntas eliminatorias automaticas antes del analisis; descarte inmediato con feedback transparente |
| **Cribado IA** | Revision manual de CVs (horas/dias) | La IA puntua y clasifica candidatos en segundos |
| **Colaboracion** | Cadenas de emails, hojas de calculo, reuniones | Espacios de trabajo compartidos en tiempo real con evaluacion en vivo |
| **Programacion** | Intercambio de emails ida y vuelta | Auto-programacion inteligente con integracion de calendario |
| **Sesgo** | Evaluaciones desestructuradas y subjetivas | Scorecards estructurados con anonimizacion asistida por IA |
| **Experiencia del Candidato** | Estado opaco, respuestas lentas | Seguimiento transparente, chatbot de asistencia, feedback rapido |
| **Analitica** | Informes estaticos generados manualmente | Dashboards en tiempo real con insights predictivos |

### 1.3 Ventajas Competitivas

1. **Arquitectura IA-Nativa**: Cada flujo de trabajo — desde el cribado hasta la programacion — esta mejorado por modelos de IA disenados especificamente para seleccion de personal. No es una funcionalidad; es la base.

2. **Contratacion Colaborativa en Tiempo Real**: Inspirado en herramientas como Figma y Notion, LTI permite que reclutadores y responsables de contratacion evaluen candidatos simultaneamente con cursores en vivo, comentarios e agregacion instantanea de puntuaciones.

3. **Automatizacion Inteligente del Pipeline**: Reglas de automatizacion configurables en cada etapa del pipeline. Los candidatos pueden ser cribados, avanzados, rechazados (con feedback personalizado) y programados automaticamente — sin intervencion humana para decisiones rutinarias.

4. **Contratacion con Sesgo Reducido**: Criterios de evaluacion estructurados, anonimizacion de datos identificativos asistida por IA, y analitica de diversidad garantizan que las decisiones de contratacion se basen en el merito.

5. **Ecosistema de Integraciones Abierto**: Conectores nativos con mas de 50 portales de empleo, sistemas de calendario, plataformas HRIS y herramientas de comunicacion, ademas de una API amigable para desarrolladores para integraciones personalizadas.

---

## 2. Funciones Principales

### 2.1 Gestion de Puestos y Distribucion Multicanal

- Creacion de puestos con descripciones detalladas, requisitos y rangos salariales
- Generacion y optimizacion de descripciones de puesto asistida por IA (lenguaje inclusivo, SEO)
- Publicacion con un clic en multiples portales de empleo (LinkedIn, Indeed, Glassdoor, etc.), pagina de carreras de la empresa y redes sociales
- Seguimiento de rendimiento por canal (visualizaciones, candidaturas, calidad)

### 2.2 Criba Rapida por Criterios Deal-Breaker

Antes de invertir tiempo en el analisis completo del CV, LTI filtra candidatos mediante preguntas eliminatorias sobre criterios clave (expectativa salarial, modalidad de trabajo, disponibilidad de incorporacion, permiso de trabajo, etc.). El comportamiento se adapta segun el canal de origen:

| Canal de origen | Comportamiento |
|---|---|
| **Career page de LTI** | Cuestionario eliminatorio integrado en el formulario de candidatura, antes de subir el CV |
| **LinkedIn / Indeed** (con soporte de screening questions) | Las preguntas deal-breaker se sincronizan automaticamente al publicar la oferta; las respuestas se importan con la candidatura |
| **Plataformas sin soporte de preguntas** | Al recibir la candidatura, se envia automaticamente un cuestionario breve por email/SMS. La candidatura queda en estado "Pendiente de criba" hasta que el candidato responda |

- Preguntas eliminatorias configurables por puesto (3-5 criterios deal-breaker)
- Descarte automatico con feedback transparente al candidato si no cumple criterios minimos
- Override manual del reclutador para excepciones justificadas

### 2.3 Cribado y Clasificacion de Candidatos con IA

- Parsing automatico de CVs (PDF, DOCX, perfiles de LinkedIn)
- Puntuacion IA: candidatos clasificados por ajuste a los requisitos del puesto
- Resumenes de candidatos generados por IA destacando fortalezas, carencias y riesgos
- Criterios de cribado configurables con ajuste de ponderaciones
- Deteccion de candidatos duplicados entre posiciones

### 2.4 Pipeline de Contratacion Colaborativo

- Pipeline visual estilo Kanban con etapas personalizables por posicion
- Evaluacion de candidatos en tiempo real: reclutadores y managers puntuan y comentan simultaneamente
- Plantillas de scorecards estructurados con criterios configurables
- @menciones, hilos de discusion y notas compartidas en los perfiles de candidatos
- Vista de consenso: puntuaciones agregadas con indicadores de acuerdo/desacuerdo

### 2.5 Programacion Automatizada de Entrevistas

- Integracion con calendarios (Google Calendar, Microsoft Outlook, Calendly)
- La IA sugiere franjas horarias optimas segun la disponibilidad de los entrevistadores y las preferencias del candidato
- Invitaciones automatizadas por email/SMS con enlaces de videoconferencia
- Coordinacion de entrevistas en panel con multiples entrevistadores
- Recordatorios automaticos y flujo de reprogramacion

### 2.6 Dashboard de Analitica e Informes

- KPIs en tiempo real: time-to-hire, coste por contratacion, velocidad del pipeline, efectividad por fuente
- Metricas de diversidad e inclusion
- Seguimiento del rendimiento de reclutadores
- Analitica predictiva: probabilidad de aceptacion del candidato, tiempo estimado de cobertura
- Constructor de informes personalizado con capacidad de exportacion

### 2.7 Gestion de Relaciones con Candidatos (CRM)

- Gestion de talent pool para candidatos pasivos
- Campanas de nurturing automatizadas (secuencias de email)
- Portal del candidato con transparencia del estado de la candidatura
- Chatbot con IA para preguntas frecuentes y pre-cribado
- Recopilacion de feedback de candidatos rechazados

---

## 3. Lean Canvas

```text
+---------------------+---------------------+---------------------+---------------------+---------------------+
|   PROBLEMA          |   SOLUCION          |   PROPUESTA DE      |  VENTAJA            |  SEGMENTOS DE       |
|                     |                     |   VALOR UNICA       |  COMPETITIVA        |  CLIENTES           |
| 1. El cribado       | 1. Auto-cribado y   |                     | - Modelos de IA     | - Empresas medianas |
|    manual es lento  |    clasificacion    | "Contrata un 50%    |   propietarios      |   (50-500           |
|    e inconsistente  |    con IA           |  mas rapido con IA  |   entrenados con    |    empleados)       |
|                     |                     |  que piensa como    |   datos de          |                     |
| 2. Colaboracion     | 2. Espacios de      |  tu mejor           |   resultados de     | - Departamentos     |
|    fragmentada      |    evaluacion       |  reclutador"        |   contratacion      |   de RRHH de        |
|    entre RRHH y     |    compartidos en   |                     |                     |   grandes empresas  |
|    managers         |    tiempo real      | El primer ATS donde | - Motor de          |   (500+ empleados)  |
|                     |                     | IA y humanos        |   colaboracion en   |                     |
| 3. Mala experiencia | 3. Pipelines de     | colaboran en        |   tiempo real       | - Agencias de       |
|    del candidato    |    automatizacion   | tiempo real para    |   (dificil de       |   seleccion         |
|    sin transparencia|    con triggers IA  | tomar mejores       |   replicar)         |                     |
|                     |                     | decisiones de       |                     |                     |
|                     |                     | contratacion        | - Efectos de red    |                     |
|                     |                     |                     |   de datos de       |                     |
|                     |                     |                     |   evaluacion        |                     |
+---------------------+---------------------+---------------------+---------------------+---------------------+
|   METRICAS CLAVE                          |   CANALES                                                       |
|                                           |                                                                 |
| - Time-to-hire (objetivo: reduccion 50%)  | - Equipo de ventas B2B directo                                  |
| - Precision del cribado IA (>90%)         | - Crecimiento product-led (tier gratuito para < 5 posiciones)   |
| - Tasa de adopcion (DAU/MAU > 60%)        | - Marketing de contenidos y SEO (liderazgo de opinion en RRHH)  |
| - NPS > 50                                | - Partnerships con consultorias de RRHH                         |
| - Ingresos recurrentes mensuales (MRR)    | - Marketplace de integraciones (exposicion via partners)        |
|                                           |                                                                 |
+-------------------------------------------+-----------------------------------------------------------------+
|   ESTRUCTURA DE COSTES                    |   FUENTES DE INGRESOS                                           |
|                                           |                                                                 |
| - Infraestructura cloud (AWS/GCP)         | - Suscripcion SaaS (niveles: Starter/Professional/Enterprise)   |
| - Computacion IA/ML y entrenamiento       | - Funciones IA premium (cribado avanzado, analitica predictiva) |
| - Equipo de ingenieria (60% del budget)   | - Acceso API para integraciones de terceros                     |
| - Ventas y marketing (25%)                | - Servicios de implementacion y onboarding                      |
| - Customer success y soporte (15%)        | - Marketplace de datos (benchmarks anonimizados del sector)     |
|                                           |                                                                 |
+-------------------------------------------+-----------------------------------------------------------------+
```

### Diagrama Lean Canvas (Visual)

```mermaid
block-beta
    columns 5
    
    block:problems:1
        columns 1
        A["PROBLEMA"]
        B["1. Cribado manual\nes lento"]
        C["2. Colaboracion\nfragmentada"]
        D["3. Mala experiencia\ndel candidato"]
    end
    
    block:solution:1
        columns 1
        E["SOLUCION"]
        F["1. Auto-cribado y\nclasificacion con IA"]
        G["2. Evaluacion\ncompartida en\ntiempo real"]
        H["3. Pipelines de\nautomatizacion"]
    end
    
    block:uvp:1
        columns 1
        I["PROPUESTA DE\nVALOR UNICA"]
        J["Contrata un 50%\nmas rapido con IA\nque piensa como\ntu mejor reclutador"]
    end
    
    block:advantage:1
        columns 1
        K["VENTAJA\nCOMPETITIVA"]
        L["Modelos IA\npropietarios + motor\nde colaboracion\nen tiempo real"]
    end
    
    block:segments:1
        columns 1
        M["SEGMENTOS DE\nCLIENTES"]
        N["Empresas\nmedianas"]
        O["RRHH de\ngrandes empresas"]
        P["Agencias de\nseleccion"]
    end
```

---

## 4. Casos de Uso Principales

### 4.1 Caso de Uso 1: Cribado de Candidatos con IA

**Actor**: Reclutador

**Descripcion**: Un reclutador publica un puesto de trabajo con preguntas eliminatorias configuradas. El sistema criba candidatos por criterios deal-breaker antes de invertir en el analisis completo, y despues puntua y clasifica automaticamente con IA las candidaturas que superan la criba, presentando una lista priorizada para revision humana.

**Precondiciones**:
- El reclutador esta autenticado y tiene una cuenta de empresa activa
- El puesto ha sido creado con requisitos definidos y preguntas eliminatorias configuradas (ej. rango salarial, modalidad de trabajo, disponibilidad)

**Flujo Principal**:
1. El reclutador configura las preguntas deal-breaker del puesto y publica en los canales seleccionados
2. El sistema distribuye la oferta a los portales de empleo configurados (sincronizando preguntas en plataformas que lo soporten) y la pagina de empleo
3. Los candidatos responden las preguntas eliminatorias y envian su candidatura
4. El sistema evalua las respuestas deal-breaker automaticamente
5. Si el candidato no cumple criterios minimos → descarte automatico con feedback transparente
6. Si supera la criba → el sistema parsea el CV y extrae datos estructurados
7. El motor de IA puntua a cada candidato frente a los requisitos del puesto
8. La IA genera un resumen de cada candidato (fortalezas, carencias, riesgos)
9. El sistema presenta la lista de candidatos clasificada al reclutador
10. El reclutador revisa las recomendaciones de la IA y mueve candidatos a la siguiente etapa o los rechaza

**Flujos Alternativos**:
- 3a. Candidatura desde plataforma sin soporte de preguntas → LTI envia cuestionario por email/SMS; candidatura en estado "Pendiente de criba" hasta respuesta
- 5a. El reclutador hace override del descarte automatico para una excepcion justificada
- 6a. El parsing del CV falla → El sistema lo marca para entrada manual de datos
- 8a. La puntuacion de confianza de la IA es baja → Candidato marcado para revision manual
- 10a. El reclutador no esta de acuerdo con la puntuacion IA → Bucle de feedback para mejorar el modelo

**Postcondiciones**:
- Los candidatos que no cumplen deal-breakers estan descartados con feedback inmediato
- Los candidatos restantes estan puntuados, clasificados y disponibles en el pipeline
- Los candidatos rechazados por IA reciben feedback personalizado automaticamente

```mermaid
sequenceDiagram
    actor R as Reclutador
    participant LTI as Plataforma LTI
    participant AI as Motor de IA
    participant JB as Portales de Empleo
    actor C as Candidato

    R->>LTI: Crear puesto + configurar preguntas deal-breaker
    R->>LTI: Publicar puesto
    LTI->>JB: Distribuir oferta (+ sincronizar preguntas)
    JB-->>C: Oferta visible
    C->>LTI: Responder preguntas + enviar candidatura
    
    LTI->>LTI: Evaluar respuestas deal-breaker

    alt No cumple criterios minimos
        LTI-->>C: Descarte automatico + feedback transparente
    else Cumple criterios (o pendiente de criba)
        LTI->>AI: Parsear CV y extraer datos
        AI-->>LTI: Datos estructurados del candidato
        LTI->>AI: Puntuar candidato vs. requisitos
        AI-->>LTI: Puntuacion IA + resumen + alertas
        LTI-->>R: Presentar lista de candidatos clasificada
        R->>LTI: Revisar y avanzar/rechazar candidatos
        LTI-->>C: Notificacion de estado (avanzado/rechazado)
    end
    
    Note over R,AI: Bucle de feedback: las decisiones del<br/>reclutador mejoran el modelo IA
```

---

### 4.2 Caso de Uso 2: Evaluacion Colaborativa de Candidatos

**Actores**: Reclutador, Responsable de Contratacion (Hiring Manager)

**Descripcion**: Despues de que los candidatos pasan el cribado inicial, el reclutador y el responsable de contratacion colaboran en tiempo real para evaluar a los candidatos preseleccionados usando scorecards estructurados, notas compartidas y un dashboard de consenso.

**Precondiciones**:
- Los candidatos han sido cribados y movidos a la etapa de evaluacion
- El responsable de contratacion ha sido asignado al puesto
- La plantilla de scorecard de evaluacion esta configurada

**Flujo Principal**:
1. El reclutador mueve a los candidatos preseleccionados a la etapa de "Evaluacion"
2. El sistema notifica al responsable de contratacion con un enlace al espacio de evaluacion compartido
3. El responsable de contratacion abre el perfil del candidato y el scorecard de evaluacion
4. Tanto el reclutador como el responsable puntuan al candidato de forma independiente en criterios predefinidos
5. Anaden comentarios y notas en tiempo real (visibles mutuamente en vivo)
6. El sistema agrega las puntuaciones y destaca areas de acuerdo/desacuerdo
7. El reclutador y el responsable discuten discrepancias mediante comentarios con hilos
8. Se alcanza el consenso; el candidato avanza a entrevista o es rechazado

**Flujos Alternativos**:
- 4a. Se invita a evaluadores adicionales → El sistema envia enlaces de acceso
- 6a. Se detecta un desacuerdo fuerte → El sistema sugiere una sesion de calibracion
- 8a. No hay consenso → Se escala a un decisor (ej. VP)

**Postcondiciones**:
- El candidato tiene puntuaciones de evaluacion agregadas de todos los evaluadores
- La decision (avanzar/rechazar) queda registrada con trazabilidad completa
- El candidato es notificado de su estado

```mermaid
sequenceDiagram
    actor R as Reclutador
    participant LTI as Plataforma LTI
    participant RT as Motor Tiempo Real
    actor HM as Responsable de Contratacion

    R->>LTI: Mover candidatos a etapa de Evaluacion
    LTI-->>HM: Notificacion: candidatos listos para revision
    
    par Evaluacion en Paralelo
        R->>LTI: Abrir espacio de evaluacion compartido
        HM->>LTI: Abrir espacio de evaluacion compartido
    end
    
    R->>RT: Puntuar candidato en criterios
    RT-->>HM: Puntuacion visible en vivo
    HM->>RT: Puntuar candidato en criterios
    RT-->>R: Puntuacion visible en vivo
    
    R->>RT: Anadir comentario sobre candidato
    RT-->>HM: Comentario aparece en tiempo real
    HM->>RT: Responder al comentario
    RT-->>R: Respuesta visible inmediatamente
    
    LTI->>LTI: Agregar puntuaciones y detectar consenso
    LTI-->>R: Dashboard de consenso (areas de acuerdo/desacuerdo)
    LTI-->>HM: Dashboard de consenso (areas de acuerdo/desacuerdo)
    
    R->>LTI: Decision final: avanzar a entrevista
    LTI-->>HM: Confirmacion de la decision
```

---

### 4.3 Caso de Uso 3: Programacion Automatizada de Entrevistas

**Actores**: Reclutador, Candidato, Entrevistador(es)

**Descripcion**: Una vez que un candidato es aprobado para entrevista, el sistema coordina automaticamente la disponibilidad de todas las partes, propone franjas horarias optimas, envia invitaciones con enlaces de video y gestiona las reprogramaciones.

**Precondiciones**:
- El candidato ha sido avanzado a la etapa de Entrevista
- Los entrevistadores han conectado sus calendarios a LTI
- El tipo y duracion de la entrevista han sido configurados

**Flujo Principal**:
1. El reclutador activa la programacion de entrevista para un candidato
2. El sistema consulta la disponibilidad de los calendarios de los entrevistadores
3. La IA selecciona las 3 mejores franjas horarias considerando: disponibilidad del entrevistador, zona horaria del candidato, equilibrio de carga de entrevistas
4. El sistema envia al candidato un email/SMS con las franjas seleccionables
5. El candidato selecciona su franja preferida a traves del portal de candidatos
6. El sistema crea eventos de calendario para todas las partes con enlace de videoconferencia
7. El sistema envia emails de confirmacion con detalles de la entrevista y materiales de preparacion
8. 24h antes: El sistema envia recordatorios automaticos a todas las partes

**Flujos Alternativos**:
- 3a. No se encuentran franjas disponibles → El sistema sugiere ampliar el rango de fechas o entrevistadores alternativos
- 5a. El candidato no responde en 48h → Recordatorio de seguimiento automatico
- 5b. El candidato solicita horarios diferentes → El sistema propone nuevas franjas
- 7a. El entrevistador cancela → El sistema reprograma automaticamente con el candidato

**Postcondiciones**:
- La entrevista esta programada en los calendarios de todos los participantes
- La sala de videoconferencia esta creada
- Todas las partes han recibido confirmacion y recordatorios
- La entrevista aparece en el pipeline de contratacion con seguimiento de estado

```mermaid
sequenceDiagram
    actor R as Reclutador
    participant LTI as Plataforma LTI
    participant AI as Programador IA
    participant CAL as Servicio de Calendario
    actor INT as Entrevistador
    actor C as Candidato

    R->>LTI: Activar programacion de entrevista
    LTI->>CAL: Obtener disponibilidad del entrevistador
    CAL-->>LTI: Franjas horarias disponibles
    LTI->>AI: Optimizar seleccion de franjas
    AI-->>LTI: Top 3 franjas recomendadas
    LTI-->>C: Email/SMS con opciones de horario
    C->>LTI: Seleccionar franja preferida
    LTI->>CAL: Crear eventos de calendario (todas las partes)
    CAL-->>INT: Invitacion de calendario + enlace de video
    CAL-->>C: Invitacion de calendario + enlace de video
    LTI-->>R: Confirmacion: entrevista programada
    LTI-->>C: Email con materiales de preparacion
    
    Note over LTI: 24h antes de la entrevista
    LTI-->>INT: Recordatorio automatico
    LTI-->>C: Recordatorio automatico
    
    alt El entrevistador cancela
        INT->>LTI: Cancelar entrevista
        LTI->>AI: Buscar franjas alternativas
        AI-->>LTI: Nuevas franjas recomendadas
        LTI-->>C: Opciones de reprogramacion
    end
```

---

## 5. Modelo de Datos

### 5.1 Diagrama Entidad-Relacion

```mermaid
erDiagram
    COMPANY {
        uuid id PK
        varchar name
        varchar domain
        varchar logo_url
        enum subscription_plan
        timestamp created_at
        timestamp updated_at
    }

    DEPARTMENT {
        uuid id PK
        varchar name
        uuid company_id FK
        timestamp created_at
    }

    USER {
        uuid id PK
        varchar email
        varchar password_hash
        varchar first_name
        varchar last_name
        enum role
        uuid company_id FK
        varchar avatar_url
        boolean is_active
        timestamp created_at
        timestamp updated_at
    }

    JOB_POSITION {
        uuid id PK
        varchar title
        text description
        text requirements
        varchar location
        enum location_type
        decimal salary_min
        decimal salary_max
        enum employment_type
        enum status
        uuid department_id FK
        uuid created_by FK
        timestamp published_at
        date closing_date
        timestamp created_at
        timestamp updated_at
    }

    CANDIDATE {
        uuid id PK
        varchar email
        varchar first_name
        varchar last_name
        varchar phone
        varchar linkedin_url
        varchar resume_url
        text resume_text
        enum source
        jsonb parsed_data
        timestamp created_at
        timestamp updated_at
    }

    APPLICATION {
        uuid id PK
        uuid candidate_id FK
        uuid job_position_id FK
        uuid current_stage_id FK
        enum status
        decimal ai_score
        text ai_summary
        jsonb ai_analysis
        text cover_letter
        timestamp applied_at
        timestamp updated_at
    }

    PIPELINE_STAGE {
        uuid id PK
        varchar name
        integer order_index
        uuid job_position_id FK
        boolean is_automated
        jsonb automation_config
        timestamp created_at
    }

    INTERVIEW {
        uuid id PK
        uuid application_id FK
        uuid interviewer_id FK
        timestamp scheduled_at
        integer duration_minutes
        enum interview_type
        enum status
        varchar meeting_url
        text notes
        text feedback
        timestamp created_at
        timestamp updated_at
    }

    EVALUATION {
        uuid id PK
        uuid application_id FK
        uuid evaluator_id FK
        uuid stage_id FK
        integer overall_rating
        enum recommendation
        text comments
        timestamp created_at
    }

    EVALUATION_CRITERIA {
        uuid id PK
        uuid evaluation_id FK
        varchar criteria_name
        integer score
        text comment
    }

    NOTIFICATION {
        uuid id PK
        uuid user_id FK
        varchar type
        varchar title
        text message
        boolean is_read
        jsonb metadata
        timestamp created_at
    }

    ACTIVITY_LOG {
        uuid id PK
        uuid user_id FK
        varchar entity_type
        uuid entity_id
        varchar action
        jsonb details
        timestamp created_at
    }

    SCREENING_QUESTION {
        uuid id PK
        uuid job_position_id FK
        varchar question_text
        enum answer_type
        varchar expected_answer
        boolean is_eliminatory
        integer display_order
        timestamp created_at
    }

    SCREENING_RESPONSE {
        uuid id PK
        uuid application_id FK
        uuid screening_question_id FK
        varchar answer_value
        boolean passed
        enum source_channel
        timestamp answered_at
    }

    JOB_PUBLICATION {
        uuid id PK
        uuid job_position_id FK
        varchar channel
        varchar external_id
        enum status
        integer views
        integer applications
        timestamp published_at
        timestamp expires_at
    }

    COMPANY ||--o{ DEPARTMENT : "has"
    COMPANY ||--o{ USER : "employs"
    DEPARTMENT ||--o{ JOB_POSITION : "owns"
    USER ||--o{ JOB_POSITION : "creates"
    JOB_POSITION ||--o{ PIPELINE_STAGE : "has stages"
    JOB_POSITION ||--o{ APPLICATION : "receives"
    JOB_POSITION ||--o{ JOB_PUBLICATION : "published to"
    CANDIDATE ||--o{ APPLICATION : "submits"
    APPLICATION ||--|| PIPELINE_STAGE : "is at"
    APPLICATION ||--o{ INTERVIEW : "has"
    APPLICATION ||--o{ EVALUATION : "receives"
    USER ||--o{ INTERVIEW : "conducts"
    USER ||--o{ EVALUATION : "writes"
    EVALUATION ||--o{ EVALUATION_CRITERIA : "contains"
    PIPELINE_STAGE ||--o{ EVALUATION : "belongs to"
    JOB_POSITION ||--o{ SCREENING_QUESTION : "defines"
    APPLICATION ||--o{ SCREENING_RESPONSE : "has"
    SCREENING_QUESTION ||--o{ SCREENING_RESPONSE : "answered by"
    USER ||--o{ NOTIFICATION : "receives"
    USER ||--o{ ACTIVITY_LOG : "generates"
```

### 5.2 Descripcion de Entidades

| Entidad | Descripcion | Relaciones Clave |
|---|---|---|
| **Company** | Organizacion que usa LTI. Contiene informacion de suscripcion y facturacion. | Padre de User y Department |
| **Department** | Unidad de negocio dentro de una empresa (ej. Ingenieria, Marketing). | Contiene JobPosition |
| **User** | Usuario del sistema: reclutador, responsable de contratacion o administrador. | Crea posiciones, evalua candidatos, realiza entrevistas |
| **JobPosition** | Rol abierto con descripcion, requisitos y rango salarial. | Tiene un pipeline multi-etapa, recibe Application |
| **Candidate** | Persona que aplica a puestos. Almacena datos del CV parseado. | Envia Application a multiples posiciones |
| **Application** | Vinculo entre un Candidate y un JobPosition. Registra la puntuacion IA y la etapa actual. | Entidad central que conecta el recorrido del candidato |
| **PipelineStage** | Paso en el pipeline de contratacion (ej. Cribado, Entrevista, Oferta). Configurable por puesto. | Contiene reglas de automatizacion |
| **Interview** | Reunion programada entre un entrevistador y un candidato. | Vinculada a una Application y un User (entrevistador) |
| **Evaluation** | Valoracion estructurada de un candidato por un evaluador en una etapa del pipeline. | Contiene multiples EvaluationCriteria puntuados |
| **EvaluationCriteria** | Dimension individual puntuada dentro de una Evaluation (ej. habilidades tecnicas, comunicacion). | Parte de una Evaluation |
| **Notification** | Notificacion in-app para usuarios sobre eventos del pipeline. | Enviada a User |
| **ActivityLog** | Trazabilidad de todas las acciones en el sistema. | Registra quien hizo que y cuando |
| **ScreeningQuestion** | Pregunta eliminatoria deal-breaker configurada por puesto (ej. expectativa salarial, modalidad de trabajo). | Definida por JobPosition, respondida via ScreeningResponse |
| **ScreeningResponse** | Respuesta de un candidato a una pregunta eliminatoria, con resultado de aprobado/no aprobado y canal de origen. | Vincula Application con ScreeningQuestion |
| **JobPublication** | Registro de una oferta publicada en un canal especifico con metricas de rendimiento. | Vincula JobPosition con distribucion externa |

---

## 6. Diseno del Sistema a Alto Nivel

### 6.1 Vision General de la Arquitectura

LTI sigue una **arquitectura de microservicios** desplegada en infraestructura cloud (AWS/GCP). El sistema esta dividido en servicios especificos por dominio que se comunican mediante un bus de eventos para operaciones asincronas y REST/gRPC para llamadas sincronas.

**Decisiones arquitectonicas clave**:

- **API Gateway**: Punto de entrada unico para todas las peticiones de los clientes, gestionando autenticacion, rate limiting y enrutamiento
- **Arquitectura Dirigida por Eventos**: Los servicios publican eventos de dominio (ej. "ApplicationReceived", "CandidateScored") permitiendo bajo acoplamiento y consistencia eventual
- **CQRS para Analitica**: Modelos de lectura separados optimizados para dashboards e informes
- **Capa WebSocket**: Alimenta las funcionalidades de colaboracion en tiempo real (evaluacion en vivo, notificaciones)
- **Pipeline IA/ML**: Entorno de computacion aislado para inferencia y entrenamiento de modelos, accesible via cola de trabajos asincrona

### 6.2 Desglose de Servicios

| Servicio | Responsabilidad | Base de Datos |
|---|---|---|
| **Servicio de Autenticacion** | Autenticacion, autorizacion, SSO, gestion de usuarios | PostgreSQL |
| **Servicio de Puestos** | CRUD de puestos, configuracion de pipeline, publicacion | PostgreSQL |
| **Servicio de Candidatos** | Perfiles de candidatos, parsing de CVs, deduplicacion | PostgreSQL + Elasticsearch |
| **Servicio de Candidaturas** | Candidaturas, gestion de estado del pipeline, transiciones de etapa | PostgreSQL |
| **Servicio de IA** | Puntuacion de CVs, clasificacion de candidatos, optimizacion de descripciones, predicciones | PostgreSQL + Vector DB |
| **Servicio de Colaboracion** | Evaluacion en tiempo real, comentarios, notificaciones, presencia | Redis + PostgreSQL |
| **Servicio de Entrevistas** | Programacion, integracion con calendarios, recordatorios | PostgreSQL |
| **Servicio de Analitica** | Agregacion de metricas, dashboards, informes, analitica predictiva | ClickHouse |
| **Servicio de Integraciones** | Conectores con portales de empleo, sincronizacion HRIS, gestion de webhooks | PostgreSQL |
| **Servicio de Notificaciones** | Email, SMS, push, notificaciones in-app | PostgreSQL + Redis |

### 6.3 Diagrama de Arquitectura del Sistema

```mermaid
graph TB
    subgraph Clientes["Clientes"]
        WEB["App Web<br/>(React SPA)"]
        MOB["App Movil<br/>(React Native)"]
        CP["Portal del Candidato<br/>(Next.js)"]
        API_EXT["Consumidores<br/>API Externos"]
    end

    subgraph Gateway["Capa API"]
        AG["API Gateway<br/>(Kong/AWS API GW)"]
        WS["Servidor WebSocket<br/>(Socket.io)"]
    end

    subgraph Servicios["Microservicios"]
        AUTH["Servicio de Autenticacion"]
        JOB["Servicio de Puestos"]
        CAND["Servicio de Candidatos"]
        APP["Servicio de Candidaturas"]
        AI["Servicio de IA y<br/>Automatizacion"]
        COLLAB["Servicio de<br/>Colaboracion"]
        INT_SVC["Servicio de Entrevistas"]
        ANALYTICS["Servicio de Analitica"]
        INTEG["Servicio de Integraciones"]
        NOTIF["Servicio de Notificaciones"]
    end

    subgraph CapaDatos["Capa de Datos"]
        PG["PostgreSQL<br/>(BD Principal)"]
        ES["Elasticsearch<br/>(Busqueda)"]
        REDIS["Redis<br/>(Cache y Pub/Sub)"]
        CH["ClickHouse<br/>(Analitica)"]
        S3["Almacenamiento de Objetos<br/>(S3 - CVs/Archivos)"]
        VDB["Vector DB<br/>(Pinecone)"]
    end

    subgraph BusEventos["Bus de Eventos"]
        KAFKA["Apache Kafka /<br/>AWS EventBridge"]
    end

    subgraph Externos["Servicios Externos"]
        JB["Portales de Empleo<br/>(LinkedIn, Indeed)"]
        CAL["APIs de Calendario<br/>(Google, Outlook)"]
        EMAIL["Servicio de Email<br/>(SendGrid)"]
        SMS["Servicio de SMS<br/>(Twilio)"]
        VIDEO["Videoconferencia<br/>(Zoom, Meet)"]
        LLM["Proveedor LLM<br/>(Claude API)"]
    end

    WEB --> AG
    MOB --> AG
    CP --> AG
    API_EXT --> AG
    WEB --> WS
    MOB --> WS

    AG --> AUTH
    AG --> JOB
    AG --> CAND
    AG --> APP
    AG --> AI
    AG --> INT_SVC
    AG --> ANALYTICS
    AG --> INTEG

    WS --> COLLAB
    WS --> NOTIF

    AUTH --> PG
    JOB --> PG
    CAND --> PG
    CAND --> ES
    APP --> PG
    AI --> PG
    AI --> VDB
    COLLAB --> REDIS
    COLLAB --> PG
    INT_SVC --> PG
    ANALYTICS --> CH
    INTEG --> PG
    NOTIF --> PG
    NOTIF --> REDIS

    JOB --> KAFKA
    CAND --> KAFKA
    APP --> KAFKA
    AI --> KAFKA
    INT_SVC --> KAFKA
    KAFKA --> ANALYTICS
    KAFKA --> NOTIF
    KAFKA --> AI

    INTEG --> JB
    INT_SVC --> CAL
    INT_SVC --> VIDEO
    NOTIF --> EMAIL
    NOTIF --> SMS
    AI --> LLM

    CAND --> S3
    JOB --> S3

    style Clientes fill:#e1f5fe
    style Gateway fill:#fff3e0
    style Servicios fill:#e8f5e9
    style CapaDatos fill:#f3e5f5
    style BusEventos fill:#fff9c4
    style Externos fill:#fce4ec
```

### 6.4 Patrones Arquitectonicos Clave

- **Autenticacion**: Basada en JWT con refresh tokens. SSO via SAML/OIDC para clientes enterprise.
- **Tiempo Real**: Conexiones WebSocket gestionadas por el Servicio de Colaboracion. Usa Redis Pub/Sub para entrega de mensajes entre instancias.
- **Gestion de Archivos**: CVs y documentos subidos directamente a S3 mediante URLs pre-firmadas. El Servicio de Candidatos activa el parsing asincrono.
- **Pipeline de IA**: Las candidaturas encolan trabajos de puntuacion. El Servicio de IA los procesa asincronamente y publica resultados como eventos que consume el Servicio de Candidaturas.
- **Busqueda**: Elasticsearch potencia la busqueda de candidatos con coincidencia difusa, filtrado por habilidades y busqueda de texto completo en CVs.
- **Event Sourcing**: Las transiciones de etapas del pipeline usan event sourcing para trazabilidad completa y replay de analitica.

---

## 7. Diagrama C4 — Servicio de IA y Automatizacion

El Servicio de IA y Automatizacion es el componente mas diferenciador de LTI. Esta seccion profundiza desde el contexto del sistema hasta el nivel de componentes usando el modelo C4.

### 7.1 Nivel 1 — Contexto del Sistema

Muestra como el Servicio de IA encaja dentro del ecosistema de LTI e interactua con sistemas externos.

```mermaid
C4Context
    title Contexto del Sistema LTI - Foco en Servicio de IA y Automatizacion

    Person(reclutador, "Reclutador", "Crea puestos, revisa candidatos cribados por IA")
    Person(hm, "Responsable de Contratacion", "Evalua candidatos, da feedback a la IA")
    Person(candidato, "Candidato", "Envia candidaturas, interactua con el chatbot")

    System(lti, "Plataforma LTI", "ATS con IA nativa para el ciclo completo de contratacion")

    System_Ext(portales, "Portales de Empleo", "LinkedIn, Indeed, Glassdoor")
    System_Ext(calendario, "Sistemas de Calendario", "Google Calendar, Outlook")
    System_Ext(llm, "Proveedor LLM", "Claude API para tareas NLP")
    System_Ext(email, "Email/SMS", "SendGrid, Twilio")

    Rel(reclutador, lti, "Gestiona puestos, revisa candidatos")
    Rel(hm, lti, "Evalua y decide sobre candidatos")
    Rel(candidato, lti, "Aplica y consulta estado")
    Rel(lti, portales, "Publica ofertas, recibe candidaturas")
    Rel(lti, calendario, "Sincroniza disponibilidad, crea eventos")
    Rel(lti, llm, "Envia prompts, recibe analisis")
    Rel(lti, email, "Envia notificaciones")
```

### 7.2 Nivel 2 — Diagrama de Contenedores

Muestra los contenedores principales (unidades desplegables) dentro de LTI, destacando la posicion del Servicio de IA.

```mermaid
C4Container
    title Diagrama de Contenedores de LTI

    Person(reclutador, "Reclutador")
    Person(hm, "Responsable de Contratacion")

    System_Boundary(lti, "Plataforma LTI") {
        Container(webapp, "Aplicacion Web", "React, TypeScript", "SPA para reclutadores y responsables de contratacion")
        Container(api_gw, "API Gateway", "Kong", "Enruta, autentica, limita peticiones")
        Container(job_svc, "Servicio de Puestos", "Node.js", "CRUD de puestos y configuracion de pipeline")
        Container(cand_svc, "Servicio de Candidatos", "Node.js", "Perfiles de candidatos y busqueda")
        Container(app_svc, "Servicio de Candidaturas", "Node.js", "Gestion del ciclo de vida de candidaturas")
        Container(ai_svc, "Servicio de IA y Automatizacion", "Python, FastAPI", "Puntuacion IA, NLP, motor de automatizacion")
        Container(collab_svc, "Servicio de Colaboracion", "Node.js, Socket.io", "Evaluacion en tiempo real y comentarios")
        Container(notif_svc, "Servicio de Notificaciones", "Node.js", "Notificaciones multicanal")
        
        ContainerDb(pg, "PostgreSQL", "PostgreSQL 16", "Almacen de datos relacional principal")
        ContainerDb(redis, "Redis", "Redis 7", "Cache, pub/sub, sesiones")
        ContainerDb(vectordb, "Vector DB", "Pinecone", "Embeddings de CVs para busqueda por similitud")
        ContainerDb(es, "Elasticsearch", "ES 8", "Busqueda de texto completo de candidatos")
        
        Container(kafka, "Bus de Eventos", "Kafka", "Streaming asincrono de eventos")
    }

    System_Ext(llm, "Claude API", "LLM para analisis NLP")

    Rel(reclutador, webapp, "Usa")
    Rel(hm, webapp, "Usa")
    Rel(webapp, api_gw, "HTTPS/JSON")
    Rel(api_gw, job_svc, "REST")
    Rel(api_gw, cand_svc, "REST")
    Rel(api_gw, app_svc, "REST")
    Rel(api_gw, ai_svc, "REST")
    Rel(webapp, collab_svc, "WebSocket")
    
    Rel(app_svc, kafka, "Publica ApplicationReceived")
    Rel(kafka, ai_svc, "Consume ApplicationReceived")
    Rel(ai_svc, kafka, "Publica CandidateScored")
    Rel(kafka, app_svc, "Consume CandidateScored")
    Rel(kafka, notif_svc, "Consume todos los eventos")
    
    Rel(ai_svc, pg, "Lee/escribe")
    Rel(ai_svc, vectordb, "Almacena/consulta embeddings")
    Rel(ai_svc, llm, "Llamadas API para NLP")
    Rel(cand_svc, es, "Indexa/busca candidatos")
    Rel(collab_svc, redis, "Pub/sub para tiempo real")
```

### 7.3 Nivel 3 — Diagrama de Componentes (Servicio de IA y Automatizacion)

Profundiza en la arquitectura interna del Servicio de IA y Automatizacion, mostrando sus componentes constituyentes.

```mermaid
C4Component
    title Servicio de IA y Automatizacion - Diagrama de Componentes

    Container_Boundary(ai_svc, "Servicio de IA y Automatizacion (Python / FastAPI)") {
        Component(api, "Controlador API de IA", "FastAPI Router", "Endpoints REST para puntuacion, analisis y gestion de automatizaciones")
        Component(event_consumer, "Consumidor de Eventos", "Kafka Consumer", "Escucha eventos ApplicationReceived, FeedbackProvided")
        Component(resume_parser, "Parser de CVs", "Python, pdfplumber", "Extrae datos estructurados de CVs en PDF/DOCX")
        Component(scoring_engine, "Motor de Puntuacion", "Python, scikit-learn", "Calcula puntuacion de ajuste candidato-puesto usando modelo ML")
        Component(nlp_analyzer, "Analizador NLP", "LangChain, Claude API", "Genera resumenes de candidatos, analiza descripciones, detecta sesgo")
        Component(embedding_service, "Servicio de Embeddings", "sentence-transformers", "Crea embeddings vectoriales para busqueda semantica de CVs")
        Component(automation_engine, "Motor de Automatizacion", "Python, motor de reglas", "Ejecuta reglas configurables de automatizacion del pipeline")
        Component(feedback_loop, "Procesador de Feedback", "Python", "Incorpora decisiones del reclutador para reentrenar el modelo")
        Component(jd_optimizer, "Optimizador de Descripciones", "LangChain, Claude API", "Optimiza descripciones de puestos para inclusividad y SEO")
    }

    ContainerDb(pg, "PostgreSQL", "Config. modelos IA, historial de puntuaciones, reglas de automatizacion")
    ContainerDb(vectordb, "Vector DB (Pinecone)", "Embeddings de CVs para busqueda por similitud")
    ContainerDb(s3, "Almacenamiento de Objetos (S3)", "Archivos de CVs originales")
    Container(kafka, "Bus de Eventos (Kafka)", "Streaming asincrono de eventos")
    System_Ext(llm, "Claude API", "Proveedor LLM para tareas NLP")

    Rel(event_consumer, kafka, "Consume eventos")
    Rel(event_consumer, resume_parser, "Activa parsing de CV")
    Rel(event_consumer, scoring_engine, "Activa puntuacion")
    Rel(event_consumer, automation_engine, "Activa reglas de automatizacion")

    Rel(api, scoring_engine, "Puntuacion bajo demanda")
    Rel(api, nlp_analyzer, "Analisis bajo demanda")
    Rel(api, jd_optimizer, "Optimizar descripcion de puesto")
    Rel(api, automation_engine, "CRUD reglas de automatizacion")

    Rel(resume_parser, s3, "Descarga archivo de CV")
    Rel(resume_parser, embedding_service, "Texto a embedding")
    Rel(embedding_service, vectordb, "Almacena/consulta embeddings")
    
    Rel(scoring_engine, pg, "Lee config. modelo, escribe puntuaciones")
    Rel(scoring_engine, vectordb, "Consultas de similitud")
    
    Rel(nlp_analyzer, llm, "Prompts para analisis")
    Rel(jd_optimizer, llm, "Prompts para optimizacion")
    
    Rel(automation_engine, pg, "Lee reglas")
    Rel(automation_engine, kafka, "Publica acciones (advance, reject, notify)")

    Rel(feedback_loop, pg, "Lee decisiones del reclutador")
    Rel(feedback_loop, scoring_engine, "Actualiza pesos del modelo")
```

### 7.4 Descripcion de Componentes del Servicio de IA

| Componente | Tecnologia | Responsabilidad |
|---|---|---|
| **Controlador API de IA** | FastAPI Router | Expone endpoints REST para operaciones de IA bajo demanda: puntuacion, analisis, optimizacion de descripciones y gestion de reglas de automatizacion |
| **Consumidor de Eventos** | Kafka Consumer | Escucha eventos de dominio (nuevas candidaturas, feedback) y orquesta el pipeline de procesamiento IA |
| **Parser de CVs** | pdfplumber, docx2txt | Extrae texto y datos estructurados (experiencia laboral, formacion, habilidades) de los archivos de CV subidos |
| **Motor de Puntuacion** | scikit-learn, XGBoost | Calcula una puntuacion de ajuste candidato-puesto usando un modelo ML que considera coincidencia de habilidades, nivel de experiencia y similitud semantica |
| **Analizador NLP** | LangChain + Claude API | Genera resumenes legibles de candidatos, identifica fortalezas y senales de alerta, y realiza analisis de sentimiento de cartas de presentacion |
| **Servicio de Embeddings** | sentence-transformers | Convierte el texto de los CVs en embeddings vectoriales almacenados en Pinecone para busqueda rapida de similitud semantica contra los requisitos del puesto |
| **Motor de Automatizacion** | Motor de reglas personalizado | Evalua reglas if-then configurables en cada etapa del pipeline (ej. "si puntuacion IA > 85, auto-avanzar a entrevista") |
| **Procesador de Feedback** | Python, tarea programada | Recopila periodicamente las decisiones de aceptacion/rechazo de los reclutadores y las usa para afinar el modelo de puntuacion, cerrando el ciclo humano-en-el-bucle |
| **Optimizador de Descripciones** | LangChain + Claude API | Analiza descripciones de puestos buscando lenguaje sesgado, jerga y SEO; sugiere mejoras para inclusividad y alcance |

### 7.5 Flujo de Procesamiento IA

```mermaid
flowchart LR
    A[Evento: Nueva<br/>Candidatura] --> B[Consumidor de Eventos]
    B --> C[Parser de CVs]
    C --> D{Parsing<br/>exitoso?}
    D -- Si --> E[Servicio de<br/>Embeddings]
    D -- No --> F[Marcar para<br/>revision manual]
    E --> G[Motor de<br/>Puntuacion]
    G --> H[Analizador<br/>NLP]
    H --> I[Motor de<br/>Automatizacion]
    I --> J{Reglas<br/>coinciden?}
    J -- Auto-avanzar --> K[Publicar:<br/>CandidateAdvanced]
    J -- Auto-rechazar --> L[Publicar:<br/>CandidateRejected]
    J -- Sin coincidencia --> M[Publicar:<br/>CandidateScored<br/>Pendiente de revision]

    style A fill:#fff9c4
    style K fill:#c8e6c9
    style L fill:#ffcdd2
    style M fill:#e1f5fe
```

---

## Apendice: Resumen del Stack Tecnologico

| Capa | Tecnologia | Justificacion |
|---|---|---|
| **Frontend** | React, TypeScript, TailwindCSS | UI moderna basada en componentes con tipado seguro |
| **Movil** | React Native | Comparticion de codigo con web, rendimiento nativo |
| **API Gateway** | Kong / AWS API Gateway | Probado en produccion, ecosistema de plugins |
| **Servicios Backend** | Node.js (TypeScript) | Desarrollo rapido, I/O asincrono, gran ecosistema |
| **Servicio de IA** | Python, FastAPI | Ecosistema ML (scikit-learn, PyTorch, LangChain) |
| **Base de Datos Principal** | PostgreSQL 16 | Fiable, soporte JSONB, excelente rendimiento |
| **Busqueda** | Elasticsearch 8 | Busqueda de texto completo, coincidencia difusa, agregaciones |
| **Cache** | Redis 7 | Gestion de sesiones, pub/sub, estado en tiempo real |
| **BD de Analitica** | ClickHouse | Almacenamiento columnar, consultas analiticas sub-segundo |
| **Vector DB** | Pinecone | Busqueda de similitud vectorial gestionada a escala |
| **Bus de Eventos** | Apache Kafka | Streaming de eventos duradero y ordenado |
| **Almacenamiento de Objetos** | AWS S3 | Almacenamiento escalable de archivos para CVs y documentos |
| **LLM** | Claude API (Anthropic) | NLP de ultima generacion para analisis y generacion |
| **Email** | SendGrid | Email transaccional y de campanas fiable |
| **SMS** | Twilio | Entrega de SMS global |
| **Infraestructura** | AWS (ECS/EKS), Terraform | Despliegue cloud escalable, gestionado con IaC |
| **CI/CD** | GitHub Actions | Integrado con el flujo de desarrollo |
| **Monitorizacion** | Datadog / Grafana | Observabilidad completa: metricas, logs, trazas |
