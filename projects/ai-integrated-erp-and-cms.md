# Case Study: AI-Integrated Specialist Consultancy ERP & CMS

### Context
An established B2B advisory firm needed a bespoke internal **ERP and CMS platform** to replace fragmented spreadsheets and rigid off-the-shelf tools. Because client engagements involved complex, non-standard technical assessments and multi-year payout timelines, the business required custom operational workflows alongside automated client communications and reporting.

### Technical Solution
I architected a decoupled, cloud-hosted platform on **AWS** that unified CRM data, accounting records, and internal specialist workflows with an AI orchestration layer.

- **Frontend**: **React** with **TypeScript** for bespoke operational dashboards and client reporting views.
- **Backend & AI Orchestration**: **Python (FastAPI)** microservices handling workflow automation, document processing, and LLM orchestration.
- **Database**: **PostgreSQL** (Amazon RDS) with JSONB fields to support wildly varying case schemas across different client types.
- **AI Integration**: **AWS Bedrock** (Claude 3 / Titan Embeddings) with **pgvector** for retrieval-augmented generation (RAG) over internal guidance and historical case notes.
- **Integrations**: **Salesforce API** (lead and account sync) and **Sage API** (automated milestone invoicing and collections tracking).
- **Infrastructure**: AWS ECS (Fargate), S3 for encrypted document storage, and SQS for asynchronous background processing.

---

### System Architecture

```mermaid
flowchart TD
    Specialist([Technical Specialist]) --> UI[React Operational Portal]
    AccountMgr([Account Manager]) --> UI
    
    subgraph AWS_Cloud [AWS Cloud]
        UI --> API[FastAPI Backend & Orchestrator]
        API --> RDS[(PostgreSQL + pgvector)]
        API --> S3[S3 Document Vault]
        API --> SQS[SQS Task Queue]
        SQS --> Worker[Python AI Worker]
        Worker --> Bedrock[AWS Bedrock LLM]
    end
    
    API <--> Salesforce[Salesforce CRM]
    API <--> Sage[Sage Accounting]
```
AI-Driven Workflows & Automation
1. Account Manager Co-Pilot (RAG Case Summaries)
Technical specialists recorded dense, jargon-heavy assessment notes in the ERP, while account managers needed plain-English updates when clients called in.

Logic Flow: When a specialist updates a case, an asynchronous worker chunks the notes and stores embeddings in pgvector. Account managers query a built-in assistant that retrieves the latest case status and regulatory guidelines via AWS Bedrock, generating accurate, client-ready summaries without exposing raw internal working notes.

2. Automated Knowledge Base & CMS Drafting

Structured Content Generation: The internal CMS uses LLM pipelines with strict Pydantic schema validation to draft tailored client milestone reports, follow-up questionnaires, and retention proposals based on historical claim outcomes.

3. Retention & Collections Intelligence

Pipeline Prioritisation: Cross-referencing Salesforce account activity with Sage payout schedules, the system flags high-value clients approaching renewal windows and automates staggered invoicing triggers once multi-year claims settle.

```mermaid
sequenceDiagram
    participant Spec as Technical Specialist
    participant API as FastAPI Backend
    participant DB as "PostgreSQL / pgvector"
    participant Bedrock as AWS Bedrock
    participant AM as Account Manager

    Spec->>API: Submit complex case assessment
    API->>DB: Save structured case data (JSONB)
    API-->>DB: Store text embeddings asynchronously
    AM->>API: Request plain-English client update
    API->>DB: Retrieve case context & guidelines
    DB-->>API: Return relevant context
    API->>Bedrock: Prompt with strict output schema
    Bedrock-->>API: Return validated summary
    API-->>AM: Display client-ready update
```

Quality, Security & Compliance
Data Isolation & Privacy: Enterprise endpoints on AWS Bedrock ensured zero client data retention or model training on proprietary financial records.

Schema Guardrails: Enforced strict runtime validation on all AI-generated outputs before writing to the CMS or triggering client communications.

Automated Testing: Built unit and integration test suites with pytest (mocking external Salesforce, Sage, and Bedrock responses) alongside Playwright E2E tests for core operational flows.

Key Outcomes
Replaced disconnected manual trackers with a single operational source of truth tailored to complex, variable case structures.

Cut account manager prep time before client calls by surfacing instant, plain-English summaries of specialist technical notes.

Streamlined multi-year invoicing and renewal tracking through automated Salesforce and Sage synchronisation.
