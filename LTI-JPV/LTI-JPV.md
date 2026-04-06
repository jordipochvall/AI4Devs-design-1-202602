# LTI - The AI-Native Applicant Tracking System

---

## 1. Product Description

### 1.1 Overview

**LTI** (Leading Talent Intelligence) is a next-generation Applicant Tracking System built from the ground up with artificial intelligence at its core. Unlike legacy ATS platforms that bolt AI features onto decades-old architectures, LTI reimagines the entire recruitment workflow around three pillars: **intelligent automation**, **real-time collaboration**, and **data-driven decision-making**.

LTI covers the full hiring lifecycle: job creation, multi-channel publishing, application intake, AI-powered screening, collaborative evaluation, interview scheduling, and offer management — all within a single, modern platform.

### 1.2 Added Value

| Dimension | Traditional ATS | LTI |
|---|---|---|
| **Screening** | Manual resume review (hours/days) | AI scores and ranks candidates in seconds |
| **Collaboration** | Email chains, spreadsheets, meetings | Real-time shared workspaces with live evaluation |
| **Scheduling** | Back-and-forth emails | Intelligent auto-scheduling with calendar integration |
| **Bias** | Unstructured, subjective evaluations | Structured scorecards with AI-assisted anonymization |
| **Candidate Experience** | Black-box status, slow responses | Transparent tracking, chatbot assistance, fast feedback |
| **Analytics** | Static reports generated manually | Real-time dashboards with predictive insights |

### 1.3 Competitive Advantages

1. **AI-Native Architecture**: Every workflow — from screening to scheduling — is enhanced by AI models purpose-built for recruitment. This is not a feature; it's the foundation.

2. **Real-Time Collaborative Hiring**: Inspired by tools like Figma and Notion, LTI enables recruiters and hiring managers to evaluate candidates simultaneously with live cursors, comments, and instant score aggregation.

3. **Intelligent Pipeline Automation**: Configurable automation rules at every pipeline stage. Candidates can be auto-screened, auto-advanced, auto-rejected (with personalized feedback), and auto-scheduled — without human intervention for routine decisions.

4. **Bias-Reduced Hiring**: Structured evaluation criteria, AI-powered anonymization of identifying details, and diversity analytics ensure hiring decisions are based on merit.

5. **Open Integration Ecosystem**: Native connectors to 50+ job boards, calendar systems, HRIS platforms, and communication tools, plus a developer-friendly API for custom integrations.

---

## 2. Main Functions

### 2.1 Job Management & Multi-Channel Distribution

- Create job positions with rich descriptions, requirements, and salary ranges
- AI-assisted job description generation and optimization (inclusive language, SEO)
- One-click publishing to multiple job boards (LinkedIn, Indeed, Glassdoor, etc.), company career page, and social media
- Track performance per channel (views, applications, quality)

### 2.2 AI-Powered Candidate Screening & Ranking

- Automatic resume parsing (PDF, DOCX, LinkedIn profiles)
- AI scoring: candidates ranked by fit against job requirements
- AI-generated candidate summaries highlighting strengths, gaps, and risks
- Configurable screening criteria with weight adjustments
- Duplicate candidate detection across positions

### 2.3 Collaborative Hiring Pipeline

- Visual Kanban-style pipeline with customizable stages per position
- Real-time candidate evaluation: recruiters and hiring managers score and comment simultaneously
- Structured scorecard templates with configurable criteria
- @mentions, threaded discussions, and shared notes on candidate profiles
- Consensus view: aggregated scores with agreement/disagreement indicators

### 2.4 Automated Interview Scheduling

- Calendar integration (Google Calendar, Microsoft Outlook, Calendly)
- AI suggests optimal time slots based on interviewer availability and candidate preferences
- Automated email/SMS invitations with video conferencing links
- Panel interview coordination across multiple interviewers
- Automatic reminders and rescheduling flow

### 2.5 Analytics & Reporting Dashboard

- Real-time KPIs: time-to-hire, cost-per-hire, pipeline velocity, source effectiveness
- Diversity and inclusion metrics
- Recruiter performance tracking
- Predictive analytics: likelihood of candidate acceptance, projected time-to-fill
- Custom report builder with export capabilities

### 2.6 Candidate Relationship Management (CRM)

- Talent pool management for passive candidates
- Automated nurture campaigns (email sequences)
- Candidate portal with application status transparency
- AI chatbot for candidate FAQs and pre-screening
- Feedback collection from rejected candidates

---

## 3. Lean Canvas

```
+---------------------+---------------------+---------------------+---------------------+---------------------+
|   PROBLEM           |   SOLUTION          |   UNIQUE VALUE      |  UNFAIR ADVANTAGE   |  CUSTOMER SEGMENTS  |
|                     |                     |   PROPOSITION       |                     |                     |
| 1. Manual screening | 1. AI-powered auto- |                     | - Proprietary AI    | - Mid-market         |
|    is slow and      |    screening and    | "Hire 50% faster    |   models trained    |   companies          |
|    inconsistent     |    ranking          |  with AI that        |   on hiring outcome |   (50-500 employees) |
|                     |                     |  thinks like your   |   data              |                     |
| 2. Fragmented       | 2. Real-time shared |  best recruiter"    |                     | - Enterprise HR      |
|    collaboration    |    evaluation       |                     | - Real-time collab  |   departments        |
|    between HR and   |    workspaces       | The first ATS where |   engine (hard to   |   (500+ employees)   |
|    hiring managers  |                     | AI and humans       |   replicate)        |                     |
|                     | 3. Configurable     | collaborate in      |                     | - Recruitment        |
| 3. Poor candidate   |    automation       | real time to make   | - Network effects   |   agencies           |
|    experience with  |    pipelines with   | better hiring       |   from shared       |                     |
|    no transparency  |    AI triggers      | decisions, faster   |   evaluation data   |                     |
|                     |                     |                     |                     |                     |
+---------------------+---------------------+---------------------+---------------------+---------------------+
|   KEY METRICS                             |   CHANNELS                                                      |
|                                           |                                                                 |
| - Time-to-hire (target: 50% reduction)    | - Direct B2B sales team                                         |
| - AI screening accuracy (>90%)            | - Product-led growth (free tier for < 5 positions)              |
| - User adoption rate (DAU/MAU > 60%)      | - Content marketing & SEO (HR thought leadership)               |
| - NPS > 50                                | - Partnerships with HR consultancies                            |
| - Monthly recurring revenue (MRR)         | - Integration marketplace (exposure through partner platforms)  |
|                                           |                                                                 |
+-------------------------------------------+-----------------------------------------------------------------+
|   COST STRUCTURE                          |   REVENUE STREAMS                                               |
|                                           |                                                                 |
| - Cloud infrastructure (AWS/GCP)          | - SaaS subscription (tiered: Starter/Professional/Enterprise)   |
| - AI/ML compute and model training        | - Premium AI features (advanced screening, predictive analytics)|
| - Engineering team (60% of budget)        | - API access for third-party integrations                       |
| - Sales & marketing (25%)                 | - Implementation & onboarding services                          |
| - Customer success & support (15%)        | - Data insights marketplace (anonymized industry benchmarks)    |
|                                           |                                                                 |
+-------------------------------------------+-----------------------------------------------------------------+
```

### Lean Canvas Diagram (Visual)

```mermaid
block-beta
    columns 5
    
    block:problems:1
        columns 1
        A["PROBLEM"]
        B["1. Manual screening\nis slow"]
        C["2. Fragmented\ncollaboration"]
        D["3. Poor candidate\nexperience"]
    end
    
    block:solution:1
        columns 1
        E["SOLUTION"]
        F["1. AI auto-screening\n& ranking"]
        G["2. Real-time shared\nevaluation"]
        H["3. Automation\npipelines"]
    end
    
    block:uvp:1
        columns 1
        I["UNIQUE VALUE\nPROPOSITION"]
        J["Hire 50% faster\nwith AI that thinks\nlike your best\nrecruiter"]
    end
    
    block:advantage:1
        columns 1
        K["UNFAIR\nADVANTAGE"]
        L["Proprietary AI\nmodels + real-time\ncollab engine"]
    end
    
    block:segments:1
        columns 1
        M["CUSTOMER\nSEGMENTS"]
        N["Mid-market\ncompanies"]
        O["Enterprise HR"]
        P["Recruitment\nagencies"]
    end
```

---

## 4. Main Use Cases

### 4.1 Use Case 1: AI-Powered Candidate Screening

**Actor**: Recruiter

**Description**: A recruiter publishes a job position and the system automatically receives, parses, scores, and ranks incoming applications using AI, presenting a prioritized shortlist for human review.

**Preconditions**:
- Recruiter is authenticated and has an active company account
- Job position has been created with requirements defined

**Main Flow**:
1. Recruiter publishes the job position to selected channels
2. System distributes the posting to configured job boards and career page
3. Candidates submit applications (resume + cover letter)
4. System parses resumes and extracts structured data
5. AI engine scores each candidate against job requirements
6. AI generates a summary for each candidate (strengths, gaps, risks)
7. System presents ranked candidate list to recruiter
8. Recruiter reviews AI recommendations and moves candidates to next stage or rejects

**Alternative Flows**:
- 4a. Resume parsing fails → System flags for manual data entry
- 6a. AI confidence score is low → Candidate flagged for manual review
- 8a. Recruiter disagrees with AI score → Feedback loop to improve model

**Postconditions**:
- Candidates are scored, ranked, and available in the pipeline
- Rejected candidates receive personalized feedback automatically

```mermaid
sequenceDiagram
    actor R as Recruiter
    participant LTI as LTI Platform
    participant AI as AI Engine
    participant JB as Job Boards
    actor C as Candidate

    R->>LTI: Create & publish job position
    LTI->>JB: Distribute job posting
    JB-->>C: Job posting visible
    C->>LTI: Submit application (resume + cover letter)
    LTI->>AI: Parse resume & extract data
    AI-->>LTI: Structured candidate data
    LTI->>AI: Score candidate vs. requirements
    AI-->>LTI: AI score + summary + risk flags
    LTI-->>R: Present ranked candidate list
    R->>LTI: Review & advance/reject candidates
    LTI-->>C: Status notification (advanced/rejected)
    
    Note over R,AI: Feedback loop: Recruiter decisions<br/>improve AI model over time
```

---

### 4.2 Use Case 2: Collaborative Candidate Evaluation

**Actors**: Recruiter, Hiring Manager

**Description**: After candidates pass initial screening, the recruiter and hiring manager collaborate in real time to evaluate shortlisted candidates using structured scorecards, shared notes, and a consensus dashboard.

**Preconditions**:
- Candidates have been screened and moved to evaluation stage
- Hiring manager has been assigned to the position
- Evaluation scorecard template is configured

**Main Flow**:
1. Recruiter moves shortlisted candidates to "Evaluation" stage
2. System notifies the hiring manager with a link to the shared evaluation workspace
3. Hiring manager opens the candidate profile and evaluation scorecard
4. Both recruiter and hiring manager independently score the candidate on predefined criteria
5. They add comments and notes in real time (visible to each other live)
6. System aggregates scores and highlights agreement/disagreement areas
7. Recruiter and hiring manager discuss disagreements via threaded comments
8. Consensus is reached; candidate is either advanced to interview or rejected

**Alternative Flows**:
- 4a. Additional evaluators are invited → System sends access links
- 6a. Strong disagreement detected → System suggests a calibration discussion
- 8a. No consensus → Escalated to a decision-maker (e.g., VP)

**Postconditions**:
- Candidate has aggregated evaluation scores from all evaluators
- Decision (advance/reject) is recorded with full audit trail
- Candidate is notified of their status

```mermaid
sequenceDiagram
    actor R as Recruiter
    participant LTI as LTI Platform
    participant RT as Real-Time Engine
    actor HM as Hiring Manager

    R->>LTI: Move candidates to Evaluation stage
    LTI-->>HM: Notification: candidates ready for review
    
    par Parallel Evaluation
        R->>LTI: Open shared evaluation workspace
        HM->>LTI: Open shared evaluation workspace
    end
    
    R->>RT: Score candidate on criteria
    RT-->>HM: Live score update visible
    HM->>RT: Score candidate on criteria
    RT-->>R: Live score update visible
    
    R->>RT: Add comment on candidate
    RT-->>HM: Comment appears in real time
    HM->>RT: Reply to comment
    RT-->>R: Reply visible immediately
    
    LTI->>LTI: Aggregate scores & detect consensus
    LTI-->>R: Consensus dashboard (agree/disagree areas)
    LTI-->>HM: Consensus dashboard (agree/disagree areas)
    
    R->>LTI: Final decision: advance to interview
    LTI-->>HM: Decision confirmation
```

---

### 4.3 Use Case 3: Automated Interview Scheduling

**Actor**: Recruiter, Candidate, Interviewer(s)

**Description**: Once a candidate is approved for interview, the system automatically coordinates availability across all parties, proposes optimal time slots, sends invitations with video links, and handles rescheduling.

**Preconditions**:
- Candidate has been advanced to the Interview stage
- Interviewer(s) have connected their calendars to LTI
- Interview type and duration have been configured

**Main Flow**:
1. Recruiter triggers interview scheduling for a candidate
2. System reads interviewer(s) calendar availability
3. AI selects top 3 optimal time slots considering: interviewer availability, candidate timezone, interview load balancing
4. System sends candidate an email/SMS with selectable time slots
5. Candidate selects preferred slot via the candidate portal
6. System creates calendar events for all parties with video conferencing link
7. System sends confirmation emails with interview details and preparation materials
8. 24h before: System sends automated reminders to all parties

**Alternative Flows**:
- 3a. No available slots found → System suggests expanding date range or alternative interviewers
- 5a. Candidate doesn't respond within 48h → Automated follow-up reminder
- 5b. Candidate requests different times → System proposes new slots
- 7a. Interviewer cancels → System automatically reschedules with candidate

**Postconditions**:
- Interview is scheduled in all participants' calendars
- Video conferencing room is created
- All parties have received confirmation and reminders
- Interview appears in the hiring pipeline with status tracking

```mermaid
sequenceDiagram
    actor R as Recruiter
    participant LTI as LTI Platform
    participant AI as AI Scheduler
    participant CAL as Calendar Service
    actor INT as Interviewer
    actor C as Candidate

    R->>LTI: Trigger interview scheduling
    LTI->>CAL: Fetch interviewer availability
    CAL-->>LTI: Available time slots
    LTI->>AI: Optimize slot selection
    AI-->>LTI: Top 3 recommended slots
    LTI-->>C: Email/SMS with time slot options
    C->>LTI: Select preferred slot
    LTI->>CAL: Create calendar events (all parties)
    CAL-->>INT: Calendar invite + video link
    CAL-->>C: Calendar invite + video link
    LTI-->>R: Confirmation: interview scheduled
    LTI-->>C: Preparation materials email
    
    Note over LTI: 24h before interview
    LTI-->>INT: Automated reminder
    LTI-->>C: Automated reminder
    
    alt Interviewer cancels
        INT->>LTI: Cancel interview
        LTI->>AI: Find alternative slots
        AI-->>LTI: New recommended slots
        LTI-->>C: Rescheduling options
    end
```

---

## 5. Data Model

### 5.1 Entity-Relationship Diagram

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
    USER ||--o{ NOTIFICATION : "receives"
    USER ||--o{ ACTIVITY_LOG : "generates"
```

### 5.2 Entity Descriptions

| Entity | Description | Key Relationships |
|---|---|---|
| **Company** | Organization using LTI. Holds subscription and billing info. | Parent of Users and Departments |
| **Department** | Business unit within a company (e.g., Engineering, Marketing). | Owns Job Positions |
| **User** | System user: recruiter, hiring manager, or admin. | Creates positions, evaluates candidates, conducts interviews |
| **Job Position** | Open role with description, requirements, and salary range. | Has a multi-stage pipeline, receives applications |
| **Candidate** | Person applying for jobs. Stores parsed resume data. | Submits applications across multiple positions |
| **Application** | Link between a candidate and a job position. Tracks AI score and current stage. | Central entity connecting candidate journey |
| **Pipeline Stage** | Step in the hiring pipeline (e.g., Screening, Interview, Offer). Configurable per position. | Contains automation rules |
| **Interview** | Scheduled meeting between an interviewer and a candidate. | Linked to an application and a user (interviewer) |
| **Evaluation** | Structured assessment of a candidate by an evaluator at a pipeline stage. | Contains multiple scored criteria |
| **Evaluation Criteria** | Individual scored dimension within an evaluation (e.g., technical skills, communication). | Part of an evaluation |
| **Notification** | In-app notification for users about pipeline events. | Sent to users |
| **Activity Log** | Audit trail of all actions in the system. | Tracks who did what and when |
| **Job Publication** | Record of a job posting on a specific channel with performance metrics. | Links job to external distribution |

---

## 6. High-Level System Design

### 6.1 Architecture Overview

LTI follows a **microservices architecture** deployed on cloud infrastructure (AWS/GCP). The system is divided into domain-specific services that communicate via an event bus for asynchronous operations and REST/gRPC for synchronous calls.

**Key architectural decisions**:

- **API Gateway**: Single entry point for all client requests, handling authentication, rate limiting, and routing
- **Event-Driven Architecture**: Services publish domain events (e.g., "ApplicationReceived", "CandidateScored") enabling loose coupling and eventual consistency
- **CQRS for Analytics**: Separate read models optimized for dashboards and reporting
- **WebSocket Layer**: Powers real-time collaboration features (live evaluation, notifications)
- **AI/ML Pipeline**: Isolated compute environment for model inference and training, accessed via async job queue

### 6.2 Service Breakdown

| Service | Responsibility | Database |
|---|---|---|
| **Auth Service** | Authentication, authorization, SSO, user management | PostgreSQL |
| **Job Service** | Job position CRUD, pipeline configuration, publishing | PostgreSQL |
| **Candidate Service** | Candidate profiles, resume parsing, deduplication | PostgreSQL + Elasticsearch |
| **Application Service** | Applications, pipeline state management, stage transitions | PostgreSQL |
| **AI Service** | Resume scoring, candidate ranking, job description optimization, predictions | PostgreSQL + Vector DB |
| **Collaboration Service** | Real-time evaluation, comments, notifications, presence | Redis + PostgreSQL |
| **Interview Service** | Scheduling, calendar integration, reminders | PostgreSQL |
| **Analytics Service** | Metrics aggregation, dashboards, reports, predictive analytics | ClickHouse |
| **Integration Service** | Job board connectors, HRIS sync, webhook management | PostgreSQL |
| **Notification Service** | Email, SMS, push, in-app notifications | PostgreSQL + Redis |

### 6.3 System Architecture Diagram

```mermaid
graph TB
    subgraph Clients["Clients"]
        WEB["Web App<br/>(React SPA)"]
        MOB["Mobile App<br/>(React Native)"]
        CP["Candidate Portal<br/>(Next.js)"]
        API_EXT["External API<br/>Consumers"]
    end

    subgraph Gateway["API Layer"]
        AG["API Gateway<br/>(Kong/AWS API GW)"]
        WS["WebSocket Server<br/>(Socket.io)"]
    end

    subgraph Services["Microservices"]
        AUTH["Auth Service"]
        JOB["Job Service"]
        CAND["Candidate Service"]
        APP["Application Service"]
        AI["AI & Automation<br/>Service"]
        COLLAB["Collaboration<br/>Service"]
        INT_SVC["Interview Service"]
        ANALYTICS["Analytics Service"]
        INTEG["Integration Service"]
        NOTIF["Notification Service"]
    end

    subgraph DataLayer["Data Layer"]
        PG["PostgreSQL<br/>(Primary DB)"]
        ES["Elasticsearch<br/>(Search)"]
        REDIS["Redis<br/>(Cache & Pub/Sub)"]
        CH["ClickHouse<br/>(Analytics)"]
        S3["Object Storage<br/>(S3 - Resumes/Files)"]
        VDB["Vector DB<br/>(Pinecone)"]
    end

    subgraph EventBus["Event Bus"]
        KAFKA["Apache Kafka /<br/>AWS EventBridge"]
    end

    subgraph External["External Services"]
        JB["Job Boards<br/>(LinkedIn, Indeed)"]
        CAL["Calendar APIs<br/>(Google, Outlook)"]
        EMAIL["Email Service<br/>(SendGrid)"]
        SMS["SMS Service<br/>(Twilio)"]
        VIDEO["Video Conferencing<br/>(Zoom, Meet)"]
        LLM["LLM Provider<br/>(Claude API)"]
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

    style Clients fill:#e1f5fe
    style Gateway fill:#fff3e0
    style Services fill:#e8f5e9
    style DataLayer fill:#f3e5f5
    style EventBus fill:#fff9c4
    style External fill:#fce4ec
```

### 6.4 Key Architecture Patterns

- **Authentication**: JWT-based with refresh tokens. SSO via SAML/OIDC for enterprise customers.
- **Real-Time**: WebSocket connections managed by the Collaboration Service. Uses Redis Pub/Sub for cross-instance message delivery.
- **File Handling**: Resumes and documents uploaded directly to S3 via pre-signed URLs. The Candidate Service triggers async parsing.
- **AI Pipeline**: Applications enqueue scoring jobs. The AI Service processes them asynchronously, publishes results as events that the Application Service consumes.
- **Search**: Elasticsearch powers candidate search with fuzzy matching, skill-based filtering, and full-text search across resumes.
- **Event Sourcing**: Pipeline stage transitions are event-sourced for complete audit trail and analytics replay.

---

## 7. C4 Diagram — AI & Automation Service

The AI & Automation Service is LTI's most differentiating component. This section drills down from the system context to the component level using the C4 model.

### 7.1 Level 1 — System Context

Shows how the AI Service fits within the broader LTI ecosystem and interacts with external systems.

```mermaid
C4Context
    title LTI System Context - AI & Automation Service Focus

    Person(recruiter, "Recruiter", "Creates jobs, reviews AI-screened candidates")
    Person(hm, "Hiring Manager", "Evaluates candidates, provides feedback to AI")
    Person(candidate, "Candidate", "Submits applications, interacts with chatbot")

    System(lti, "LTI Platform", "AI-native ATS for the full hiring lifecycle")

    System_Ext(jobboards, "Job Boards", "LinkedIn, Indeed, Glassdoor")
    System_Ext(calendar, "Calendar Systems", "Google Calendar, Outlook")
    System_Ext(llm, "LLM Provider", "Claude API for NLP tasks")
    System_Ext(email, "Email/SMS", "SendGrid, Twilio")

    Rel(recruiter, lti, "Manages positions, reviews candidates")
    Rel(hm, lti, "Evaluates and decides on candidates")
    Rel(candidate, lti, "Applies and tracks status")
    Rel(lti, jobboards, "Publishes jobs, receives applications")
    Rel(lti, calendar, "Syncs availability, creates events")
    Rel(lti, llm, "Sends prompts, receives analysis")
    Rel(lti, email, "Sends notifications")
```

### 7.2 Level 2 — Container Diagram

Shows the major containers (deployable units) within LTI, highlighting the AI Service's position.

```mermaid
C4Container
    title LTI Container Diagram

    Person(recruiter, "Recruiter")
    Person(hm, "Hiring Manager")

    System_Boundary(lti, "LTI Platform") {
        Container(webapp, "Web Application", "React, TypeScript", "SPA for recruiters and hiring managers")
        Container(api_gw, "API Gateway", "Kong", "Routes, authenticates, rate limits")
        Container(job_svc, "Job Service", "Node.js", "Job CRUD and pipeline config")
        Container(cand_svc, "Candidate Service", "Node.js", "Candidate profiles and search")
        Container(app_svc, "Application Service", "Node.js", "Application lifecycle management")
        Container(ai_svc, "AI & Automation Service", "Python, FastAPI", "AI scoring, NLP, automation engine")
        Container(collab_svc, "Collaboration Service", "Node.js, Socket.io", "Real-time evaluation and comments")
        Container(notif_svc, "Notification Service", "Node.js", "Multi-channel notifications")
        
        ContainerDb(pg, "PostgreSQL", "PostgreSQL 16", "Primary relational data store")
        ContainerDb(redis, "Redis", "Redis 7", "Cache, pub/sub, sessions")
        ContainerDb(vectordb, "Vector DB", "Pinecone", "Resume embeddings for similarity search")
        ContainerDb(es, "Elasticsearch", "ES 8", "Full-text candidate search")
        
        Container(kafka, "Event Bus", "Kafka", "Async event streaming")
    }

    System_Ext(llm, "Claude API", "LLM for NLP analysis")

    Rel(recruiter, webapp, "Uses")
    Rel(hm, webapp, "Uses")
    Rel(webapp, api_gw, "HTTPS/JSON")
    Rel(api_gw, job_svc, "REST")
    Rel(api_gw, cand_svc, "REST")
    Rel(api_gw, app_svc, "REST")
    Rel(api_gw, ai_svc, "REST")
    Rel(webapp, collab_svc, "WebSocket")
    
    Rel(app_svc, kafka, "Publishes ApplicationReceived")
    Rel(kafka, ai_svc, "Consumes ApplicationReceived")
    Rel(ai_svc, kafka, "Publishes CandidateScored")
    Rel(kafka, app_svc, "Consumes CandidateScored")
    Rel(kafka, notif_svc, "Consumes all events")
    
    Rel(ai_svc, pg, "Reads/writes")
    Rel(ai_svc, vectordb, "Stores/queries embeddings")
    Rel(ai_svc, llm, "API calls for NLP")
    Rel(cand_svc, es, "Indexes/searches candidates")
    Rel(collab_svc, redis, "Pub/sub for real-time")
```

### 7.3 Level 3 — Component Diagram (AI & Automation Service)

Drills into the internal architecture of the AI & Automation Service, showing its constituent components.

```mermaid
C4Component
    title AI & Automation Service - Component Diagram

    Container_Boundary(ai_svc, "AI & Automation Service (Python / FastAPI)") {
        Component(api, "AI API Controller", "FastAPI Router", "REST endpoints for scoring, analysis, and automation management")
        Component(event_consumer, "Event Consumer", "Kafka Consumer", "Listens for ApplicationReceived, FeedbackProvided events")
        Component(resume_parser, "Resume Parser", "Python, pdfplumber", "Extracts structured data from PDF/DOCX resumes")
        Component(scoring_engine, "Scoring Engine", "Python, scikit-learn", "Calculates candidate-job fit score using ML model")
        Component(nlp_analyzer, "NLP Analyzer", "LangChain, Claude API", "Generates candidate summaries, analyzes job descriptions, detects bias")
        Component(embedding_service, "Embedding Service", "sentence-transformers", "Creates vector embeddings for semantic resume matching")
        Component(automation_engine, "Automation Engine", "Python, rule engine", "Executes configurable pipeline automation rules")
        Component(feedback_loop, "Feedback Loop Processor", "Python", "Incorporates recruiter decisions to retrain scoring model")
        Component(jd_optimizer, "JD Optimizer", "LangChain, Claude API", "Optimizes job descriptions for inclusivity and SEO")
    }

    ContainerDb(pg, "PostgreSQL", "AI models config, scoring history, automation rules")
    ContainerDb(vectordb, "Vector DB (Pinecone)", "Resume embeddings for similarity search")
    ContainerDb(s3, "Object Storage (S3)", "Raw resume files")
    Container(kafka, "Event Bus (Kafka)", "Async event streaming")
    System_Ext(llm, "Claude API", "LLM provider for NLP tasks")

    Rel(event_consumer, kafka, "Consumes events")
    Rel(event_consumer, resume_parser, "Triggers resume parsing")
    Rel(event_consumer, scoring_engine, "Triggers scoring")
    Rel(event_consumer, automation_engine, "Triggers automation rules")

    Rel(api, scoring_engine, "On-demand scoring")
    Rel(api, nlp_analyzer, "On-demand analysis")
    Rel(api, jd_optimizer, "Optimize job description")
    Rel(api, automation_engine, "CRUD automation rules")

    Rel(resume_parser, s3, "Downloads resume file")
    Rel(resume_parser, embedding_service, "Text to embedding")
    Rel(embedding_service, vectordb, "Stores/queries embeddings")
    
    Rel(scoring_engine, pg, "Reads model config, writes scores")
    Rel(scoring_engine, vectordb, "Similarity queries")
    
    Rel(nlp_analyzer, llm, "Prompts for analysis")
    Rel(jd_optimizer, llm, "Prompts for optimization")
    
    Rel(automation_engine, pg, "Reads rules")
    Rel(automation_engine, kafka, "Publishes actions (advance, reject, notify)")

    Rel(feedback_loop, pg, "Reads recruiter decisions")
    Rel(feedback_loop, scoring_engine, "Updates model weights")
```

### 7.4 AI Service Component Descriptions

| Component | Technology | Responsibility |
|---|---|---|
| **AI API Controller** | FastAPI Router | Exposes REST endpoints for on-demand AI operations: scoring, analysis, JD optimization, and automation rule management |
| **Event Consumer** | Kafka Consumer | Listens for domain events (new applications, feedback) and orchestrates the AI processing pipeline |
| **Resume Parser** | pdfplumber, docx2txt | Extracts text and structured data (work history, education, skills) from uploaded resume files |
| **Scoring Engine** | scikit-learn, XGBoost | Calculates a candidate-job fit score using a trained ML model that considers skills match, experience level, and semantic similarity |
| **NLP Analyzer** | LangChain + Claude API | Generates human-readable candidate summaries, identifies strengths and red flags, and performs sentiment analysis on cover letters |
| **Embedding Service** | sentence-transformers | Converts resume text into vector embeddings stored in Pinecone for fast semantic similarity matching against job requirements |
| **Automation Engine** | Custom rule engine | Evaluates configurable if-then rules at each pipeline stage (e.g., "if AI score > 85, auto-advance to interview") |
| **Feedback Loop Processor** | Python, scheduled job | Periodically collects recruiter accept/reject decisions and uses them to fine-tune the scoring model, closing the human-in-the-loop cycle |
| **JD Optimizer** | LangChain + Claude API | Analyzes job descriptions for gendered language, jargon, and SEO; suggests improvements for inclusivity and reach |

### 7.5 AI Processing Flow

```mermaid
flowchart LR
    A[New Application<br/>Event] --> B[Event Consumer]
    B --> C[Resume Parser]
    C --> D{Parse<br/>Success?}
    D -- Yes --> E[Embedding<br/>Service]
    D -- No --> F[Flag for<br/>Manual Review]
    E --> G[Scoring<br/>Engine]
    G --> H[NLP<br/>Analyzer]
    H --> I[Automation<br/>Engine]
    I --> J{Rules<br/>Match?}
    J -- Auto-advance --> K[Publish:<br/>CandidateAdvanced]
    J -- Auto-reject --> L[Publish:<br/>CandidateRejected]
    J -- No match --> M[Publish:<br/>CandidateScored<br/>Awaiting Review]

    style A fill:#fff9c4
    style K fill:#c8e6c9
    style L fill:#ffcdd2
    style M fill:#e1f5fe
```

---

## Appendix: Technology Stack Summary

| Layer | Technology | Rationale |
|---|---|---|
| **Frontend** | React, TypeScript, TailwindCSS | Modern, component-based UI with type safety |
| **Mobile** | React Native | Code sharing with web, native performance |
| **API Gateway** | Kong / AWS API Gateway | Battle-tested, plugin ecosystem |
| **Backend Services** | Node.js (TypeScript) | Fast development, async I/O, large ecosystem |
| **AI Service** | Python, FastAPI | ML ecosystem (scikit-learn, PyTorch, LangChain) |
| **Primary Database** | PostgreSQL 16 | Reliable, JSONB support, excellent performance |
| **Search** | Elasticsearch 8 | Full-text search, fuzzy matching, aggregations |
| **Cache** | Redis 7 | Session management, pub/sub, real-time state |
| **Analytics DB** | ClickHouse | Columnar storage, sub-second analytical queries |
| **Vector DB** | Pinecone | Managed vector similarity search at scale |
| **Event Bus** | Apache Kafka | Durable, ordered event streaming |
| **Object Storage** | AWS S3 | Scalable file storage for resumes and documents |
| **LLM** | Claude API (Anthropic) | State-of-the-art NLP for analysis and generation |
| **Email** | SendGrid | Reliable transactional and campaign email |
| **SMS** | Twilio | Global SMS delivery |
| **Infrastructure** | AWS (ECS/EKS), Terraform | Scalable, IaC-managed cloud deployment |
| **CI/CD** | GitHub Actions | Integrated with development workflow |
| **Monitoring** | Datadog / Grafana | Full observability: metrics, logs, traces |
