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
### AI-Driven Workflows & Automation

#### Plain-English Client Summaries (RAG)
Technical specialists recorded dense, jargon-heavy assessment notes in the ERP, whereas account managers needed straightforward updates when clients rang in. 
To achieve this:
- Whenever a specialist updates a case, an asynchronous worker chunks the notes and stores embeddings in `pgvector`. 
- Account managers can then query an internal assistant that pulls the latest case status alongside regulatory guidelines via AWS Bedrock, generating accurate, client-ready summaries without exposing raw internal working notes.
- Using semantic vector search rather than standard keyword matching was essential because specialists and clients rarely use the same vocabulary.
- The same `pgvector` index also powers a precedent search for specialists, allowing them to query anonymised, approved historical claims to find similar technical edge cases across past engagements while maintaining strict client confidentiality.
  
##### Example use case
If a client rings up asking about eligibility for *"fixing a warehouse roof and putting in new heating,"* a traditional text search misses specialist notes logged as *"structural thermal envelope remediation and HVAC plant installation."* 
By comparing vector embeddings, `pgvector` matches the underlying meaning, retrieves both the relevant specialist note and the corresponding policy guidance, and passes them to Bedrock to draft a clear response.


#### Automated CMS & Report Drafting
To cut down on repetitive admin, the internal CMS uses LLM pipelines with strict Pydantic schema validation to draft tailored client milestone reports, follow-up questionnaires, and retention proposals based on historical claim outcomes.

#### Retention & Collections Tracking
Because multi-year claims have long payout timelines, the platform cross-references Salesforce account activity with Sage payment schedules. 
It flags high-value clients approaching renewal windows and triggers staggered invoicing workflows once claims settle.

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

### Quality, Security & Compliance

#### Data Isolation & Privacy
Because client financial and regulatory records are sensitive, all LLM calls were routed through private AWS Bedrock endpoints. 
This ensured proprietary data was not retained by third-party providers or used for model training.

#### Schema Guardrails & Human-in-the-Loop Validation
- To stop malformed or hallucinated model responses from corrupting case records, every AI-generated output passed through strict Pydantic runtime validation before being saved to the CMS. 
- For client-facing reports and complex case updates, the workflow included a lightweight human-in-the-loop review step, letting specialists quickly sign off on the AI-drafted summary to verify technical accuracy before anything was shared externally.

#### Automated Testing & AI Evaluation
Because LLM outputs are non-deterministic, standard pass/fail unit tests were not enough on their own. The testing strategy combined traditional software checks with automated AI evaluations:

- **Deterministic Plumbing (`pytest`)**: Unit and integration tests mocked Salesforce, Sage, and Bedrock responses to verify retry logic, error handling, and strict Pydantic schema enforcement without hitting live APIs.
- **Golden Dataset & LLM-as-a-Judge Evals**: Curated a benchmark set of real historical case notes paired with specialist-approved summaries. Automated eval runs scored new prompts and model updates against this baseline—using a separate evaluator LLM to check for factual faithfulness (ensuring the summary did not invent figures or eligibility claims absent from the source notes) and retrieval accuracy in `pgvector`.
- **Role-Based E2E Flows (Playwright)**: Focused end-to-end browser tests on access boundaries and human-in-the-loop sign-off workflows, verifying that account managers could only view approved client summaries rather than raw internal working notes.

---

### Key Outcomes

The platform replaced disconnected manual spreadsheets with a single operational source of truth designed around complex, variable case structures. 

Technical specialists saved significant time by logging assessments directly in the exact technical and legislative language required for regulatory submissions, rather than manually rewriting notes for non-technical colleagues. 

Reviewing and approving the AI-generated summaries proved far quicker than drafting updates from scratch, while account managers cut their pre-call preparation time. 

Automated Salesforce and Sage syncing kept multi-year invoicing and renewals on track.
