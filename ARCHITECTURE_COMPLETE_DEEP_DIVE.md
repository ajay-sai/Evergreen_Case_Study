# Complete Enterprise Architecture: Data Unification & AI for PE Finance & M&A
## PhD-Level Deep Dive – Case Study 2 (Evergreen.AI)

**Document Purpose:** Complete reference architecture for Solutions Architect interview, covering all logical layers, physical deployment, data flows, security model, observability, and scaling considerations.

**Technology Stack:** AWS-native services (Lambda, Bedrock, S3, Redshift, RDS Aurora, Cognito, API Gateway, VPC, IAM, KMS, CloudWatch, X-Ray, CloudTrail, Pinecone/Milvus).

---

## Table of Contents

1. [Architectural Principles & Design Trade-offs](#1-architectural-principles--design-trade-offs)
2. [Logical Architecture Layers](#2-logical-architecture-layers)
3. [Physical Architecture & Deployment Model](#3-physical-architecture--deployment-model)
4. [Data Flow & Movement Patterns](#4-data-flow--movement-patterns)
5. [Agent Orchestration Deep Dive](#5-agent-orchestration-deep-dive)
6. [Security & Compliance Architecture](#6-security--compliance-architecture)
7. [Observability & Reliability Patterns](#7-observability--reliability-patterns)
8. [Knowledge Management & RAG Pipeline](#8-knowledge-management--rag-pipeline)
9. [Multi-Tenancy & Isolation Strategy](#9-multi-tenancy--isolation-strategy)
10. [Performance & Scalability Considerations](#10-performance--scalability-considerations)
11. [Operational Readiness & DR/HA](#11-operational-readiness--drha)
12. [Cost Optimization & Resource Planning](#12-cost-optimization--resource-planning)
13. [MVP to Production Roadmap](#13-mvp-to-production-roadmap)

---

## 1. Architectural Principles & Design Trade-offs

### 1.1 Core Design Principles

#### A. **Serverless-First, Managed Services Preference**
- **Principle:** Use AWS managed services where possible; custom code only for business logic.
- **Rationale:**
  - Reduces operational overhead (no server patching, scaling auto).
  - Enables rapid iteration (focus on agents, not infrastructure).
  - Aligns with Evergreen.AI's vision of reproducible, scalable AI platforms.
- **Trade-off:** Less control over resource allocation; potential latency/cold start overhead for Lambda.
- **Mitigation:** Use Lambda reserved concurrency for warm pools; Provisioned Throughput for Redshift/RDS.

#### B. **Tenant Isolation by Design (Hard Multi-Tenancy)**
- **Principle:** Each portfolio company is a logical tenant with hard data isolation.
- **Rationale:**
  - PE firms require strict compliance and audit trails per portfolio.
  - Reduces blast radius of misconfiguration or security breach.
  - Enables fine-grained billing and chargeback.
- **Implementation:**
  - Separate S3 prefixes per tenant with bucket policies.
  - Separate Redshift schemas or dedicated clusters per tenant (configurable).
  - Tag-based isolation in RDS/Aurora (row-level security).
  - Cognito user groups → IAM roles → resource access.
- **Trade-off:** Operational complexity; potential cost inefficiency for small tenants.

#### C. **Event-Driven, Asynchronous Data Pipelines**
- **Principle:** Use EventBridge + Lambda for event-triggered ETL; avoid scheduled batch windows.
- **Rationale:**
  - Faster time-to-data (events trigger immediately post-source-update).
  - Flexible scheduling (daily refresh of stable tables; real-time for volatile).
  - Enables reactive scenarios (e.g., if GL ledger changes, automatically recompute metrics).
- **Trade-off:** Increased operational complexity; requires idempotence guarantees.

#### D. **Data Versioning & Immutability (Delta Lake / Iceberg Model)**
- **Principle:** All transformations produce immutable, versioned data artifacts.
- **Rationale:**
  - Enables reproducibility of agent outputs (same question = same historical data).
  - Supports time-travel queries for audits ("What did we know on this date?").
  - Simplifies rollback if data quality issues discovered.
- **Implementation:**
  - Use S3 with Iceberg format (or Parquet with versioning metadata).
  - Each pipeline run produces new version with timestamp.
  - Metric views always point to a specific version.
- **Trade-off:** Additional storage and compute for versioning; query planning complexity.

#### E. **Agent Tools as Strongly-Typed, Sandboxed Executors**
- **Principle:** Agents never directly run arbitrary code; all tools are pre-defined, validated.
- **Rationale:**
  - Prevents LLM hallucinations leading to dangerous operations (e.g., unintended data modification).
  - Easier to audit and compliance-check (tool is static, only parameters vary).
  - Simplifies testing (test tool behavior, not LLM reasoning).
- **Implementation:**
  - Agents call Lambda-backed tools with structured JSON schemas.
  - Tools validate input, execute, return structured output.
  - LLM has no direct database or filesystem access.

#### F. **Explainability & Lineage First-Class**
- **Principle:** Every agent response includes data lineage and transformation provenance.
- **Rationale:**
  - Analysts and compliance require traceability (PE / IP requirements).
  - Simplifies debugging if agent output is wrong.
  - Enables re-execution / validation workflows.
- **Implementation:**
  - Each tool call logs: inputs, SQL/query template used, data sources queried, timestamp.
  - Agent responses embed provenance metadata (JSON).
  - Dashboard shows lineage graph for any metric/insight.

---

### 1.2 Key Design Trade-offs & Resolution

| Trade-off | Option A | Option B | Decision | Reasoning |
|-----------|----------|----------|----------|-----------|
| **Tenancy Model** | Separate AWS accounts per tenant | Shared account, logical isolation (tags + IAM) | **Shared account** | Lower operational cost; easier to manage; isolation is sufficient with strict IAM/RLS. Upgrade to account-per-tenant at Stage 2. |
| **Warehouse Choice** | Redshift (dedicated cluster) | Athena (query S3 directly) | **Redshift + S3** | Redshift for curated layer (RLS, performance); Athena for ad-hoc. |
| **LLM Access** | Private endpoint (on-prem hosted LLM) | Bedrock (managed, multi-tenant) | **Bedrock** | Faster to market; less operational burden; acceptable per PE security (data not used for training by default). |
| **Vector Store** | Pinecone (managed, cloud-hosted) | Milvus (self-hosted in ECS) | **Pinecone (MVP), Milvus (Stage 2)** | MVP: Pinecone for simplicity + managed scaling. Stage 2: Milvus for cost and self-hosting if on-prem required. |
| **Agent Framework** | Custom orchestration (Lambda + DynamoDB state) | LangChain / Semantic Kernel | **LangChain (MVP)** | Proven, open-source, integrates well with Bedrock. Replace with proprietary at scale if needed. |
| **Metadata Store** | DynamoDB | Aurora PostgreSQL | **Aurora PostgreSQL** | Richer query capabilities for audit/lineage; ACID guarantees. DynamoDB only for high-frequency, simple reads. |
| **Real-Time vs. Batch Data** | Stream all data (Kinesis) | Batch + scheduled refresh | **Hybrid:** Batch for stable tables, Kinesis for GL/billing events | Trade-off latency vs. cost/complexity. |

---

## 2. Logical Architecture Layers

### 2.1 High-Level Logical Stack

```
┌─────────────────────────────────────────────────────────────┐
│                    PRESENTATION LAYER                        │
│  ┌──────────────────────┬──────────────────────────────────┐│
│  │  Analytics UI        │  Agent Chat Interface (React)    ││
│  │  (Power BI/QuickSight)  │  Voice Input / Natural Q&A   ││
│  └──────────────────────┴──────────────────────────────────┘│
│                            ↑ HTTPS / WebSocket
├─────────────────────────────────────────────────────────────┤
│                  APPLICATION / INTEGRATION LAYER             │
│  ┌────────────────┬──────────────────┬────────────────────┐ │
│  │   API Gateway  │   Agent Engine   │  Approval Workflow │ │
│  │  (REST/gRPC)   │   (LangChain)    │  (Step Functions)  │ │
│  └────────────────┴──────────────────┴────────────────────┘ │
│                            ↓ (calls tools via Lambda)
├─────────────────────────────────────────────────────────────┤
│                   ORCHESTRATION & COMPUTE LAYER              │
│  ┌──────────────┬──────────────┬──────────────────────────┐ │
│  │  Lambda      │  EventBridge │  Bedrock Agent Core      │ │
│  │  (tool exec) │  (pipelines) │  (multi-agent routing)   │ │
│  └──────────────┴──────────────┴──────────────────────────┘ │
│                            ↓ (queries & transforms)
├─────────────────────────────────────────────────────────────┤
│              KNOWLEDGE & SEMANTIC LAYER                      │
│  ┌─────────────────────┬──────────────┬──────────────────┐  │
│  │  Vector Store       │  Metadata    │  Metric          │  │
│  │  (Pinecone)         │  Store       │  Definitions     │  │
│  │  (embeddings +      │  (Aurora)    │  (Data Catalog)  │  │
│  │   chunked docs)     │              │                  │  │
│  └─────────────────────┴──────────────┴──────────────────┘  │
│                            ↓ (queried by agents)
├─────────────────────────────────────────────────────────────┤
│           ANALYTICS & WAREHOUSE LAYER                        │
│  ┌──────────────────────┬──────────────────────────────────┐ │
│  │  Redshift (curated   │  RDS Aurora (fact tables,       │ │
│  │  semantic model,     │  referential data, audit logs)   │ │
│  │  RLS, materialized   │                                  │ │
│  │  views, metrics)     │                                  │ │
│  └──────────────────────┴──────────────────────────────────┘ │
│                            ↓ (transformations)
├─────────────────────────────────────────────────────────────┤
│             DATA LAKE & STORAGE LAYER                        │
│  ┌──────────────────┬──────────────────┬──────────────────┐ │
│  │  S3 (raw)        │  S3 (cleaned)    │  S3 (curated)    │ │
│  │  Direct from     │  Deduplicated,   │  Conformed to    │ │
│  │  sources         │  null-handled    │  canonical model │ │
│  └──────────────────┴──────────────────┴──────────────────┘ │
│                            ↓ (ingested from)
├─────────────────────────────────────────────────────────────┤
│              INTEGRATION & INGESTION LAYER                   │
│  ┌────────────────────┬──────────────┬────────────────────┐ │
│  │  AWS Glue          │  Lambda +    │  VPC Endpoints     │ │
│  │  (connectors for   │  EventBridge │  (private access   │ │
│  │   ERPs, CRM,       │  (event-     │   to on-prem)      │ │
│  │   HRIS)            │   driven)    │                    │ │
│  └────────────────────┴──────────────┴────────────────────┘ │
│                            ↓ (pull data from)
├─────────────────────────────────────────────────────────────┤
│                  EXTERNAL SOURCES (Tenants)                  │
│  ┌────────────────┬──────────────┬─────────────────────────┐ │
│  │   Company A    │  Company B   │  Company C (+ more)     │ │
│  │   NetSuite     │  SAP S/4     │  Workday, Salesforce    │ │
│  │   Salesforce   │  Custom GL   │  CSV/Exports            │ │
│  └────────────────┴──────────────┴─────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

### 2.2 Layer Descriptions & Responsibilities

#### **Ingestion & Integration Layer**
- **Components:** Glue Connectors, Lambda, EventBridge, VPC Endpoints
- **Responsibility:**
  - Connect to ERPs, CRMs, HRIS via APIs, ODBC/JDBC, SFTP, webhook
  - Detect schema changes (Glue data catalog)
  - Trigger ETL on-demand or on schedule
  - Handle retries, dead-letter queues, error notifications
- **Data Volume:** Source data ingestion rates (e.g., 10s GB/day per company)
- **Latency SLA:** <30 min from source update to S3 landing

#### **Data Lake & Storage Layer**
- **Components:** S3 (landing, raw, curated zones)
- **Responsibility:**
  - Immutable staging of raw data
  - Versioning via Iceberg/Parquet metadata
  - Lifecycle management (transition to Glacier after N days)
  - Encryption at rest (KMS)
- **Data Volume:** 100GB–1TB per tenant per year (depends on data retention)
- **Cost:** ~$23/TB/month (S3 Standard); cheaper with Intelligent-Tiering

#### **Analytics & Warehouse Layer**
- **Components:** Redshift (primary), RDS Aurora (supplementary), Glue catalog
- **Responsibility:**
  - Canonical star schema (conformed dimensions, facts)
  - Role-based RLS enforcement
  - Materialized views for high-volume metrics
  - Query performance optimization (sort keys, distribution keys, compression)
- **Data Volume:** Curated layer ~10–100 GB per tenant
- **Latency SLA:** <5s for metric queries; <30s for ad-hoc analytics queries
- **Concurrency:** Support 50+ simultaneous analyst queries without degradation

#### **Knowledge & Semantic Layer**
- **Components:** Pinecone (vector store), Aurora (metadata), Data Catalog (metrics definitions)
- **Responsibility:**
  - Embed and index unstructured documents (CFO letters, IC memos, regulatory filings)
  - Store metric definitions, lineage, ownership metadata
  - Enable semantic search and RAG operations
  - Version metric definitions (SemVer for breaking changes)
- **Data Volume:** ~1M vectors per tenant (assuming ~5K docs × 200 embeddings/doc)
- **Latency SLA:** <1s for vector search (top-K retrieval); <5s for full RAG pipeline

#### **Orchestration & Compute Layer**
- **Components:** Lambda (tool execution), EventBridge (event routing), Bedrock Agent Core
- **Responsibility:**
  - Route incoming queries to appropriate agents (Diligence, Scenario, Value-Creation)
  - Execute pre-defined tools (SQL, vector search, scenario calculators) safely
  - Coordinate multi-step workflows (e.g., profile → detect anomalies → suggest actions)
  - Enforce rate limiting, timeouts, resource constraints
- **Concurrency:** 100–1000 concurrent agent executions (auto-scaling)
- **Latency SLA:** Agent response p95 <15s (includes LLM inference + tool calls)

#### **Application & Integration Layer**
- **Components:** API Gateway, Step Functions, SQS/SNS
- **Responsibility:**
  - Expose REST/gRPC endpoints for analyst portal and integrations
  - Implement human-in-the-loop approval workflows
  - Queue long-running operations (e.g., model retraining)
  - Coordinate with external tools (Teams, Slack notifications)
- **Throughput:** 1000+ requests/second (peak)
- **Availability:** 99.9% SLA (99.95% for tier-1 clients)

#### **Presentation Layer**
- **Components:** React web app (or Power BI), mobile-responsive
- **Responsibility:**
  - Render agent responses and analyst briefs
  - Show data lineage, metric definitions, audit trails
  - Provide scenario builder UI (drag-and-drop, formula editor)
  - Download reports (PDF, Excel, Word)
- **Browsers:** Chrome, Safari, Edge (last 2 versions)
- **Response time:** <3s for page load; <1s for metric drill-down

---

## 3. Physical Architecture & Deployment Model

### 3.1 AWS Account & Network Structure

```
┌─────────────────────────────────────────────────────────────┐
│              Evergreen.AI AWS Account                        │
│            (Production Account, us-east-1)                  │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌───────────────────────────────────────────────────────┐  │
│  │              VPC (10.0.0.0/16)                        │  │
│  │                                                        │  │
│  │  ┌─────────────────┬─────────────────────────────┐   │  │
│  │  │   Public Subnets (2 AZs)                   │   │  │
│  │  │   - NAT Gateways                           │   │  │
│  │  │   - API Gateway endpoints                  │   │  │
│  │  │   - ALB for portal                         │   │  │
│  │  └─────────────────┴─────────────────────────────┘   │  │
│  │                                                        │  │
│  │  ┌─────────────────┬─────────────────────────────┐   │  │
│  │  │   Private Subnets (2 AZs)                 │   │  │
│  │  │   - Lambda execution (VPC-attached)       │   │  │
│  │  │   - RDS Aurora (multi-AZ)                 │   │  │
│  │  │   - Redshift (in VPC)                     │   │  │
│  │  │   - VPC Endpoints for S3, DynamoDB, SNS  │   │  │
│  │  └─────────────────┴─────────────────────────────┘   │  │
│  │                                                        │  │
│  │  ┌─────────────────────────────────────────────────┐  │  │
│  │  │   Management Subnets (restricted access)       │  │  │
│  │  │   - Bastion hosts                             │  │  │
│  │  │   - Glue dev endpoint (optional)              │  │  │
│  │  └─────────────────────────────────────────────────┘  │  │
│  │                                                        │  │
│  └───────────────────────────────────────────────────────┘  │
│                                                              │
│  ┌───────────────────────────────────────────────────────┐  │
│  │   VPC Endpoints (Private Link)                       │  │
│  │   - S3 gateway endpoint                             │  │
│  │   - Secrets Manager                                │  │
│  │   - KMS                                            │  │
│  │   - CloudWatch Logs                                │  │
│  │   - SNS                                            │  │
│  │   - SQS                                            │  │
│  │   - API Gateway                                    │  │
│  │   - Bedrock (via custom endpoint)                  │  │
│  └───────────────────────────────────────────────────────┘  │
│                                                              │
└─────────────────────────────────────────────────────────────┘
         ↕ (VPN / AWS Direct Connect to client)
┌─────────────────────────────────────────────────────────────┐
│        PE Firm On-Prem / Private Data Center                │
│   (Optional: ERP, legacy GL, restricted data sources)       │
└─────────────────────────────────────────────────────────────┘
```

### 3.2 Multi-AZ Deployment & High Availability

**Principle:** All stateful components deployed across 2+ availability zones (AZs).

#### Compute Layer HA
- **Lambda:** Auto-scales across AZs; Lambda orchestration is inherently multi-AZ.
- **Provisioned concurrency:** Distribute across AZs to minimize impact of AZ failure.

#### Storage Layer HA
- **S3:** Automatically replicated across 3 AZs within region (built-in).
- **RDS Aurora:** Multi-AZ with automatic failover (read replicas optional).
- **Redshift:** Single cluster spans multiple AZs; coordinator node failover available.
- **Pinecone:** Managed; built-in replication (verify SLA with provider).

#### Network HA
- **API Gateway:** Regional service; automatically multi-AZ.
- **ALB:** Deployed across public subnets in 2 AZs; auto-scaling group.
- **NAT Gateway:** One per AZ for redundancy; auto-scaling on failure.

**RTO/RPO Targets:**
- **RTO (Recovery Time Objective):** <15 min for full service restoration.
- **RPO (Recovery Point Objective):** <5 min (data loss).

---

### 3.3 Physical Service Topology

#### **Data Ingestion Path**

```
Source Systems (Customer Tenants)
   ↓ (HTTPS / VPN)
AWS Glue Connectors + Lambda
   ↓
S3 Landing (raw)
   ↓ (EventBridge triggered)
Lambda Transform Job
   ↓
S3 Raw → S3 Cleaned (Iceberg)
   ↓ (Event trigger)
Redshift / Aurora Ingest Job
   ↓
Redshift (curated) + Aurora (audit logs)
   ↓
Metric Views + Semantic Layer
```

#### **Agent Execution Path**

```
Analyst Portal (React UI) or Chat Interface
   ↓ (REST / WebSocket)
API Gateway → Lambda (routing)
   ↓
Bedrock Agent Core (LangChain orchestrator)
   ├─→ Tool 1: SQL Query Lambda
   │   ↓ Redshift Spectrum / Redshift query
   │   ← Result
   ├─→ Tool 2: Vector Search Lambda
   │   ↓ Pinecone API call
   │   ← Top-K results
   └─→ Tool 3: Scenario Calculator Lambda
       ↓ Internal compute
       ← Scenario results
   ↓
LLM (Claude via Bedrock) synthesizes answer
   ↓ Lineage + outputs to Aurora (audit log)
   ↓
API Gateway → React UI
   ↓
Display brief + lineage to analyst
   ↓ (if triggered)
Human approval workflow (Step Functions → SNS → Teams)
```

---

## 4. Data Flow & Movement Patterns

### 4.1 End-to-End Data Journey (MVP Company Onboarding)

#### **T=0: Onboarding Day**

```
Step 1: Discovery
  - PE team provides ERP details (NetSuite, SAP, etc.)
  - Chart of Accounts mapping spreadsheet
  - Entity hierarchy, legal structure
  → Stored in Aurora (metadata.company_config)

Step 2: Connector Setup
  - Create Glue connection to customer ERP (or export SFTP path)
  - Add credentials to Secrets Manager (KMS-encrypted)
  - Register in EventBridge rule
  → Glue job ready for first run

Step 3: Initial Data Extract
  - Manually trigger (or scheduled for T+1)
  - Glue job extracts schema + sample data
  - Data lands in S3://raw/{company}/landing/
  - Glue Data Catalog auto-updated
```

#### **T+1 Day: Initial Data Transformation**

```
Step 4: Data Profiling
  - Lambda job runs data quality checks
    - Row counts, null rates, outliers
    - Date ranges, cardinality of dimensions
  - Findings stored in Aurora (data_quality_metrics)
  - Alert if >5% null in critical columns

Step 5: CoA Mapping
  - Team creates mapping table: local_account → canonical_account
  - Stored in Aurora (account_mapping)
  - Transformation applied: 
    SELECT original_amount * exchange_rate AS canonical_amount,
           m.canonical_account_code,
           ...
    FROM raw.gl_transactions gt
    LEFT JOIN account_mapping m ON gt.account = m.local_account

Step 6: Fact Table Population
  - Glue / Spark job transforms mapped data
  - Insert into Redshift:
    fact_financials (company_id, period, account_id, amount, currency, created_at)
  - Metadata: lineage_id (UUID), run_id, data_version
  - Previous version archived (Iceberg tombstone)
```

#### **T+2 Days: Semantic Layer & Initial Metrics**

```
Step 7: Dimension Conformance
  - Redshift dimension tables populated:
    - dim_company (id, name, sector, geography)
    - dim_account (id, code, name, level, parent_account_id)
    - dim_period (id, fiscal_year, fiscal_quarter, fiscal_month)
    - dim_currency (id, code, usd_rate_date, rate)
  - SCD Type 2 applied (slowly changing dimensions)

Step 8: Canonical Metric Definitions
  - dbt models created:
    - revenue = SUM(amount) WHERE account IN (canonical_revenue_accounts)
    - ebitda = revenue - cogs - opex + non_recurring_items
    - margin = ebitda / revenue
  - Models versioned (git tag, e.g., v1.0.0)
  - Definitions stored in Aurora (metric_definitions)

Step 9: Materialized Views
  - Create Redshift MV (refreshed hourly):
    portfolio_benchmark (company_id, metric_name, value, period, data_date)
  - Used for fast analyst queries and agent tools

Step 10: Pinecone Ingestion (Knowledge Layer)
  - Document sources identified:
    - Annual reports, CFO letters, board decks (PDFs uploaded)
    - Chart of Accounts detail (text)
  - Documents chunked (500-token windows, 100-token overlap)
  - Embedded via Bedrock embeddings API
  - Ingested into Pinecone namespace: {company_id}
```

#### **T+3 Days: Agent Activation**

```
Step 11: Diligence Agent Enablement
  - Agent's tool registry updated (SQL tool now has access to {company} schema)
  - Test queries run:
    - "Profile {Company}" → SQL query + vector search → brief
    - "What's the trend in EBITDA?" → Time-series query → trend narrative
  - Outputs logged to Aurora (agent_executions)

Step 12: Initial Analyst Interaction
  - Analyst logs in (Cognito SSO)
  - Cognito user group: "PE_Analysts_{company}"
  - Redshift RLS enforced: analyst can only see {company} data
  - Agent chat loaded; analyst asks first question
  - Agent response includes lineage (data sources, query used, timestamp)
  - If agent confidence >80%: Analyst reviews, signs off
  - If confidence <80%: Routed to human analyst for validation
  - Feedback loop: accuracy rating → agent retraining dataset
```

### 4.2 Continuous Data Refresh Pattern

#### **Intraday Refresh (Every 4 Hours)**

```
EventBridge Rule: 00:00, 04:00, 08:00, 12:00, 16:00, 20:00 UTC
  ↓
Lambda Trigger (role-based invocation)
  ├─→ Glue Job: Extract GL transactions since last run
  │   - Query: WHERE updated_at > last_etl_timestamp
  │   - Output: S3://raw/{company}/gl_incremental/{run_id}/
  │
  ├─→ Glue Job: Extract billing/revenue since last run
  │   - Similar CDC approach
  │   - Output: S3://raw/{company}/billing_incremental/{run_id}/
  │
  └─→ Glue Job: Re-export cache (dimension tables)
      - Low-frequency updates; rewrite entire
      - Output: S3://raw/{company}/dimensions/

Post-Extract Transformations (Spark job):
  - Detect & handle SCD Type 2 changes
    (e.g., if account name changed, create new dim record with effective_date)
  - Reconcile GL to subledger (if mismatch, flag for manual review)
  - Compute running balances, FX conversion

Redshift Ingest (UPSERT pattern):
  - Use Redshift's INSERT/UPDATE (or external tables + merge):
    UPDATE fact_financials SET amount = :new_amount
    WHERE company_id = :cid AND period = :period
          AND account_id = :aid;

  - If new records detected in incremental: INSERT

Materialized View Refresh:
  - REFRESH MATERIALIZED VIEW portfolio_benchmark;
  - Takes ~2-5 min for 5 companies × 100 metrics

Vector Store Refresh:
  - If new documents uploaded to S3 (detected via S3 event):
    - Lambda triggered → Download, chunk, embed, upsert to Pinecone
    - Namespace = {company_id}; doc_id = S3 object key + chunk number

Agent Notification:
  - SNS publishes: "Data for Company X refreshed at 12:15 UTC"
  - Analysts see dashboard notification: "Latest data: 15 min ago"
```

#### **Weekly Deep Reconciliation**

```
Saturday 02:00 UTC (low-traffic window):

Step 1: Full GL Reconciliation
  - Compare Redshift fact_financials balance to source GL
  - If variance >0.01%: Alert, don't update metrics
  - Log reconciliation status to Aurora

Step 2: Dimension Audit
  - Check for orphaned dimension keys (IDs with no matches in parent)
  - Detect duplicate dimension rows (business rule violations)
  - Alert if issues found

Step 3: Metric Validation
  - Re-run critical metric definitions from scratch
  - Compare to cached materialized views
  - If variance: Log anomaly, investigate

Step 4: Historical Restatement (if needed)
  - If data quality issue detected in historical period:
    - Mark records as "restatement_required"
    - Recompute affected periods
    - Generate audit trail explaining change
    - Alert analysts via Teams

Step 5: Backup & Archive
  - Export weekly snapshot to S3 Glacier
  - Redshift unload to S3 for data lake backup
  - Archive Pinecone vectors (for reproducibility)
```

---

## 5. Agent Orchestration Deep Dive

### 5.1 Multi-Agent Architecture

#### **High-Level Agent Design**

```
User Input (Natural Language Query)
   ↓
API Gateway → Lambda Router
   ↓
Intent Classification (via Claude small model or rules)
   ├─→ Intent: "Profile" → Route to Diligence Agent
   ├─→ Intent: "What-if" → Route to Scenario Agent
   ├─→ Intent: "Value-creation" → Route to Value-Creation Agent
   └─→ Intent: "Unknown" → Escalate to human
   ↓
Bedrock Agent Core (LangChain orchestrator)
   ├─ System Prompt (tailored per agent type)
   ├─ Available Tools (pre-registered, JSON schema validated)
   ├─ Tool Executor (Lambda-backed, sandboxed)
   ├─ State Manager (DynamoDB, conversation history)
   └─ Guardrails (Bedrock Guardrails service)
   ↓
Iterative Tool Use Loop:
   1. LLM reasons → selects tool
   2. Tool executor validates parameters, executes
   3. LLM observes result → selects next tool or concludes
   4. (Repeat until max_steps or conclusion)
   ↓
Synthesis & Output Generation
   ↓
Response Formatter (lineage JSON + markdown brief)
   ↓
API Gateway → React UI
```

#### **Agent Types & Tool Palettes**

**Agent 1: Diligence Agent**

**System Prompt (Conceptual):**
```
You are a financial diligence assistant for private equity investment committees.
Your role is to provide rapid, accurate profiles of portfolio companies.

For any company profile request:
1. Retrieve key financial metrics (revenue, EBITDA, margins, growth rates)
2. Identify trends (e.g., declining margins, accelerating revenue)
3. Spot red flags (missed forecasts, covenant breaches, customer concentration)
4. Highlight opportunities (operational benchmarks vs. peers, low-hanging fruit)

Always cite your sources (data table, document, timestamp).
If confidence <70%, explicitly state uncertainty.
```

**Tool Palette:**
- **SQL Query Tool** (execute parameterized queries)
  - Input: `{metric_name, company_id, time_range, group_by_dimension}`
  - Output: Tabular data + metadata (data_age, row_count, null_count)
  - Example: `get_metric(metric_name='ebitda', company_id='COMP123', periods=['2024-Q1', '2024-Q2', ...])`

- **Vector Search Tool** (retrieve similar documents + insights)
  - Input: `{query, company_id, doc_type, top_k}`
  - Output: Ranked document chunks + relevance scores
  - Example: `search_documents(query='revenue trends', company_id='COMP123', top_k=3)`

- **Anomaly Detection Tool** (compare to peer benchmark)
  - Input: `{metric_name, company_id, peer_set}`
  - Output: Percentile rank, z-score, peer comparables
  - Example: `compare_to_peers(metric='net_revenue_retention', company_id='COMP123')`

- **Time-Series Analysis Tool** (compute growth rates, trends)
  - Input: `{metric_name, company_id, method (linear|exponential|ma)}`
  - Output: Trend slope, R², volatility
  - Example: `analyze_trend(metric='ebitda', company_id='COMP123', method='linear')`

**Diligence Agent Output (Example):**
```
DILIGENCE BRIEF – TechCorp Inc.
Generated: 2025-01-24T14:30:00Z

COMPANY PROFILE
Name: TechCorp Inc. (COMP123)
Sector: SaaS / Cloud Infrastructure
Tenure: Portfolio since 2023-06-15
Last Update: 2025-01-24 02:00 UTC

KEY METRICS (LTM)
Revenue:              $45.2M (↑18% YoY)
Gross Margin:         72% (↓2pts vs. prior year)
EBITDA:               $12.1M (↓5% YoY)
EBITDA Margin:        26.8% (↓3pts)
NRR:                  110% (vs. peer avg 108%)
CAC Payback:          18 months (vs. peer avg 16)

RED FLAGS
1. EBITDA decline despite revenue growth → margin compression
   Data Source: Redshift fact_financials (confidence: 95%)
   Last Updated: 2025-01-24 02:00 UTC
   
2. Slowing growth YoY (Q4 2024 vs Q4 2023: 14% vs 24%)
   Data Source: Redshift metric_revenue_by_quarter
   Action: Investigate product/market dynamics

OPPORTUNITIES
1. Gross margin gap (72% vs. SaaS peer median 75%)
   Potential uplift: $1.4M EBITDA impact (if align to median)
   
2. Sales efficiency (CAC payback 18mo vs. peer best 12mo)
   Improvement scenario: Reduce CAC 25% or improve retention 3pts

PEER BENCHMARKS (15-company peer set)
   TechCorp  |  25th pct  |  Median  |  75th pct
EBITDA Margin:  26.8%      28.5%     32.1%     34.2%
NRR:            110%       108%      115%      120%
Payback:        18mo       15mo      16mo      18mo

Next Steps:
- Deep-dive on margin compression (ops call with CFO)
- Detailed gross margin build (COGS breakdown by product line)
- Competitive pricing analysis
```

---

**Agent 2: Scenario Agent**

**System Prompt:**
```
You are a financial modeling assistant for PE portfolio scenario planning.
Your role is to support analysts in modeling various business scenarios and their financial outcomes.

For any scenario request:
1. Validate input assumptions (growth rates, margin changes, capex, etc.)
2. Project income statement, balance sheet, cash flow
3. Calculate key metrics (EBITDA, FCF, ROIC, exit IRR)
4. Show sensitivity analysis (e.g., how IRR changes with ±2% revenue growth)

Cite the financial model version and key assumption changes.
```

**Tool Palette:**
- **Scenario Calculator Tool** (execute LBO model)
  - Input: `{company_id, assumptions: {rev_growth, ebitda_margin, tax_rate, capex_pct_rev, nwc_change, debt_schedule}}`
  - Output: Projected P&L, FCF, exit value, IRR
  - Example: `run_scenario(company_id='COMP123', assumptions={rev_growth: 0.20, ebitda_margin: 0.35})`

- **Sensitivity Analyzer Tool** (one-way or two-way sensitivity)
  - Input: `{scenario_id, variable_name, range}`
  - Output: Tornado chart (IRR impact by variable)
  - Example: `sensitivity_analysis(scenario_id='S1', variable='revenue_growth', range=[0.10, 0.30])`

- **Historical Comparables Tool** (retrieve past scenarios & outcomes)
  - Input: `{company_id, peer_scenario_set}`
  - Output: Historical exits, actual vs. projected, lessons learned
  - Example: `get_comparable_scenarios(company_id='COMP123', similar_industries=['SaaS', 'MarTech'])`

- **Monte Carlo Simulation Tool** (probabilistic outcomes)
  - Input: `{scenario_id, distributions: {rev_growth: normal(μ, σ), ...}, iterations}`
  - Output: Distribution of exit IRR, FCF, risk metrics
  - Example: `monte_carlo(scenario_id='S1', iterations=10000)`

**Scenario Agent Output (Example):**
```
SCENARIO ANALYSIS – TechCorp Inc. (COMP123)
Analyst: Jane Smith | Date: 2025-01-24 14:45 UTC

BASE CASE SCENARIO (3-year hold, 4x MOIC target)
─────────────────────────────────────────────
Entry EBITDA (LTM):      $12.1M
Entry Multiple:          10.0x
Entry Enterprise Value:  $121.0M

KEY ASSUMPTIONS:
Revenue Growth (CAGR):   18% (vs. LTM 18%)
EBITDA Margin:           30% (vs. LTM 27%, +300bps improvement)
Tax Rate:                21%
Capex (% of Rev):        3%
NWC Change:              Neutral
Debt Schedule:           Paydown $20M over 3 years

PROJECTED OUTCOMES (Year 3):
─────────────────────────────────────────────
Revenue (Yr 3):          $76.4M
EBITDA (Yr 3):           $22.9M
EBITDA Multiple (Yr 3):  9.5x (conservative exit)
Exit Enterprise Value:   $217.9M
Gross Proceeds:          $137.9M (after debt paydown)
MOIC:                    1.14x (Entry $121M)
IRR:                     4.3%

[Note: 4.3% IRR suggests 3-year hold inadequate; consider 5-year hold or higher exit multiple]

SENSITIVITY ANALYSIS (IRR vs. Revenue Growth vs. Exit EBITDA Multiple)
─────────────────────────────────────────────
                    8.5x Exit      9.5x Exit    10.5x Exit
12% Revenue Growth:  -2.1% IRR     1.2% IRR      4.2% IRR
18% Revenue Growth:  2.3% IRR      6.0% IRR      9.5% IRR
24% Revenue Growth:  6.8% IRR     10.5% IRR     14.1% IRR

[Key insight: Exit multiple is highly sensitive; focus on achieving 10x exit via multiple expansion]

OPTIMIZED SCENARIO (Value-Creation Levers)
─────────────────────────────────────────────
If achieve:
  - Revenue CAGR 24% (vs. base 18%, requires GTM acceleration)
  - EBITDA Margin 32% (vs. base 30%, via cost structure optimization)
  - Exit at 10.5x (vs. base 9.5x, via scale + multiple expansion)

Then:
  - Projected Exit Value: $327.1M
  - MOIC: 1.71x
  - IRR: 18.9% (3-year hold)

Value-Creation Roadmap:
1. Q1–Q2: GTM optimization (+2–3pts revenue growth)
2. Q2–Q3: Gross margin improvement via cost of goods (+1–2pts margin)
3. Q3–Q4: Operational leverage (SG&A de-leverage) (+1–2pts margin)
4. Year 2–3: Scale narrative for multiple expansion (target 10.5x at exit)

Data Sources:
- Historical scenarios: Redshift scenario_archive (version 2.1.0)
- Peer metrics: Pinecone document search on "SaaS multiples, 2024"
- Model: internal LBO model (v3.2) @ git commit abc123
```

---

**Agent 3: Value-Creation Agent**

**System Prompt:**
```
You are a value-creation advisor for PE portfolio companies.
Your role is to identify and quantify specific operational and financial improvement levers.

For any value-creation request:
1. Profile the company's metrics vs. peer benchmarks
2. Identify "best-in-class" achievable improvements
3. Link improvements to specific playbooks (pricing, cost reduction, working capital, etc.)
4. Quantify EBITDA and exit value impact
5. Provide implementation roadmap (quick wins, longer-term initiatives)
```

**Tool Palette:**
- **Benchmark Comparison Tool** (retrieves peer data, identifies gaps)
  - Input: `{company_id, peer_set, metrics}`
  - Output: Company vs. median/best-in-class, absolute $ opportunity
  - Example: `benchmark(company_id='COMP123', metrics=['COGS/Revenue', 'SG&A/Revenue', 'Cash Conversion Cycle'])`

- **Playbook Matcher Tool** (retrieves value-creation playbooks)
  - Input: `{company_profile: {industry, margin_gap, growth_gap, ...}}`
  - Output: Ranked playbooks (pricing, procurement, ops efficiency, etc.) with case studies
  - Example: `get_playbooks(industry='SaaS', primary_gap='gross_margin')`

- **Financial Impact Calculator** (quantifies uplift scenario)
  - Input: `{company_id, playbook_id, assumption_changes}`
  - Output: EBITDA impact, implementation cost, payback period
  - Example: `calculate_impact(company_id='COMP123', playbook='Pricing Optimization', ebitda_uplift_pct=0.05)`

- **Implementation Roadmap Tool** (sequences initiatives)
  - Input: `{company_id, playbooks: [...]}`
  - Output: Gantt chart, milestones, owner assignments, success metrics
  - Example: `build_roadmap(company_id='COMP123', playbooks=['Pricing', 'Procurement', 'SG&A'], hold_period=3)`

**Value-Creation Agent Output (Example):**
```
VALUE CREATION BLUEPRINT – TechCorp Inc. (COMP123)
Generated: 2025-01-24 15:00 UTC | Analyst: John Doe

CURRENT STATE vs. PEER MEDIAN
─────────────────────────────────────────────
Metric                TechCorp  Median (SaaS)  Gap
Gross Margin:         72%       75%            -3pts → $1.4M opportunity
EBITDA Margin:        27%       32%            -5pts → $2.3M opportunity
CAC Payback:          18mo      16mo           +2mo → $800K opportunity (NRR improvement)
DSO (Days Sales Out): 65 days   45 days        +20 days → $2.5M working capital

TOTAL IDENTIFIED OPPORTUNITY: $7.0M annual EBITDA impact (58% margin improvement)

TOP VALUE-CREATION LEVERS (Ranked by Impact & Feasibility)
─────────────────────────────────────────────

LEVER 1: Gross Margin Expansion (+2.5pts → +$1.1M EBITDA)
├─ Playbook: "Cloud Infrastructure Cost Optimization"
├─ Gap Analysis: TechCorp COGS 28% vs. peer median 25%
├─ Actions:
│  ├─ Renegotiate cloud hosting contracts (AWS, Azure commitments)
│  │  Impact: 0.5–1.0pts COGS reduction | Timeline: 60 days | Owner: VP Ops
│  ├─ Implement usage-based chargeback model (reduce waste)
│  │  Impact: 0.5pts COGS reduction | Timeline: 90 days | Owner: Engineering
│  └─ Shift to reserved instances (commit 3-year, get 30% discount)
│     Impact: 1.0pt COGS reduction | Timeline: 30 days | Owner: Finance
├─ Implementation Cost: $150K (consulting, tooling)
├─ Payback Period: <30 days
├─ Risk Level: Low (proven playbook, tested at 5+ portfolio companies)
└─ Success Metrics: COGS/Revenue < 25% by end Q2

LEVER 2: OpEx Efficiency (+1.5pts → +$680K EBITDA)
├─ Playbook: "Lean Sales & Marketing"
├─ Gap Analysis: TechCorp S&M 35% of revenue vs. peer median 28%
├─ Actions:
│  ├─ Improve sales conversion (better lead quality via marketing optimization)
│  │  Impact: Reduce CAC payback from 18mo to 15mo | Timeline: 120 days
│  ├─ Consolidate marketing vendor stack (reduce martech waste)
│  │  Impact: $400K/year savings | Timeline: 90 days
│  └─ Headcount rationalization (roles with low productivity)
│     Impact: $300K/year savings | Timeline: 60 days
├─ Implementation Cost: $100K (consulting, system migration)
├─ Payback: 3 months
├─ Risk: Medium (org change; retention risk)
└─ Success Metrics: S&M/Revenue < 30% by end Q2

LEVER 3: Working Capital Optimization (+$2.5M cash)
├─ Playbook: "Quick Cash Generation"
├─ Gap Analysis: DSO 65 days vs. peer 45 days (+$2.5M tied up)
├─ Actions:
│  ├─ Implement early payment discounts (1% discount for 10-day payment)
│  │  Impact: 10-day DSO reduction, cost ~$500K/year
│  └─ Automate AR/billing (reduce manual follow-ups)
│     Impact: 5-day DSO reduction | Timeline: 60 days
├─ Implementation Cost: $50K (tooling)
├─ Payback: <30 days (one-time cash swing)
├─ Risk: Low
└─ Success Metrics: DSO < 50 days by end Q2

[Additional levers: Pricing optimization, customer concentration reduction, M&A synergies]

CONSOLIDATED ROADMAP & FINANCIAL IMPACT
─────────────────────────────────────────────

Q1 (Jan–Mar):
├─ Quick wins (Gross margin + WC)
│  Impact: +$1.5M EBITDA, +$2.0M cash
│  Owner: Finance + Ops
└─ Early wins build momentum

Q2 (Apr–Jun):
├─ Sales efficiency + HR alignment
│  Impact: +$1.0M EBITDA
│  Owner: Sales + HR
└─ Organizational changes

Q3 (Jul–Sep):
├─ Vendor consolidation, system optimization
│  Impact: +$400K EBITDA (cumulative)
│  Owner: PMO
└─ Full embedded

UPDATED EXIT SCENARIO (with Value Creation):
Current Base Case IRR:        4.3% (3-year hold)
With Value Creation IRR:      12.8% (3-year hold) ← 800 bps improvement
Target Entry EBITDA (Yr 0):   $12.1M
Target Yr 3 EBITDA:           $29.5M (vs. $22.9M base case)
Yr 3 Exit at 10.5x:           $310M
Gross Proceeds:               $190M
MOIC:                         1.57x → 15.8% IRR

CONTINGENCY & RISKS
─────────────────────────────────────────────
Risk 1: Sales talent flight during S&M restructuring
Mitigation: Golden handcuffs for top 5 performers; clear communication

Risk 2: Cloud provider price increases (market dynamic)
Mitigation: Multi-provider strategy; cap escalation clauses

Risk 3: Customer churn if pricing changes too aggressive
Mitigation: Phased implementation; grandfathering for key accounts
```

---

### 5.2 Agent Tool Execution & Sandboxing

#### **Tool Execution Architecture**

```
Agent Request (LangChain)
   ↓ (tool_use_request event)
   ├─→ Validate tool_name against whitelist
   ├─→ Validate tool_arguments against JSON schema
   ├─→ Rate limit check (per user, per agent, per tool)
   └─→ Invoke Lambda tool executor
   
Tool Executor Lambda
   ├─ Input:
   │  ├─ tool_name: "sql_query" | "vector_search" | "scenario_calculator"
   │  ├─ tool_arguments: {...validated...}
   │  ├─ tenant_id: from JWT token (Cognito)
   │  ├─ user_id: from JWT token
   │  ├─ execution_context: {conversation_id, trace_id}
   │
   ├─ Security Checks:
   │  ├─ IAM role scoped to tenant resources
   │  ├─ Resource tags enforce isolation
   │  ├─ RLS policies apply (Redshift, Aurora)
   │
   ├─ Execution:
   │  ├─ Connect to resource (with timeout)
   │  ├─ Execute tool with bounded parameters
   │  ├─ Capture result + metadata (rows, latency, cost)
   │  ├─ Sanitize output (remove internal errors, PII)
   │
   └─ Output:
      ├─ Result JSON (data or error)
      ├─ Execution metadata (latency, rows, cost)
      ├─ Audit log entry (to Aurora)
      └─ Lineage info (for provenance)
```

#### **Specific Tool Implementations**

**Tool: SQL Query Executor**

```python
# Pseudocode

@lambda_handler(event, context):
    tool_args = event['tool_arguments']
    tenant_id = event['tenant_id']
    user_id = event['user_id']
    
    # Validate SQL is parameterized (never raw user SQL)
    query_template = APPROVED_QUERIES[tool_args['query_name']]
    
    # Validate parameters
    params = {
        'company_id': tool_args['company_id'],
        'metric': tool_args['metric'],  # Must be in allowed_metrics[tenant_id]
        'start_period': parse_date(tool_args['start_period']),
        'end_period': parse_date(tool_args['end_period']),
    }
    
    # Validate tenant has access to company_id
    if not user_company_access_check(tenant_id, params['company_id']):
        return error("Unauthorized")
    
    # Execute query (with timeout)
    try:
        result = redshift.execute_query(
            query=query_template.format(**params),
            timeout=30,  # seconds
        )
        
        # Log audit trail
        audit_log.insert({
            'tenant_id': tenant_id,
            'user_id': user_id,
            'tool_name': 'sql_query',
            'query_name': tool_args['query_name'],
            'parameters': params,
            'row_count': len(result),
            'latency_ms': result.latency,
            'timestamp': now(),
            'execution_id': context.invocation_id,
        })
        
        return {
            'status': 'success',
            'data': result.rows[:1000],  # Cap output
            'metadata': {
                'row_count': len(result),
                'data_as_of': result.data_timestamp,
                'latency_ms': result.latency,
            }
        }
        
    except Exception as e:
        audit_log.insert({'error': str(e), ...})
        return {'status': 'error', 'message': 'Query execution failed'}
```

**Tool: Vector Search (RAG)**

```python
@lambda_handler(event, context):
    tool_args = event['tool_arguments']
    tenant_id = event['tenant_id']
    
    query_text = tool_args['query']
    top_k = min(tool_args.get('top_k', 5), 20)  # Cap at 20
    doc_types = tool_args.get('doc_types', ['report', 'memo', 'board_deck'])
    
    # Embed query
    query_embedding = bedrock_embeddings.embed_text(query_text)
    
    # Search in Pinecone (scoped to tenant namespace)
    results = pinecone.query(
        vector=query_embedding,
        namespace=f"{tenant_id}",  # Namespace isolation
        top_k=top_k,
        filter={
            'doc_type': {'$in': doc_types},
            'tenant_id': tenant_id,  # Double-check filter
        },
        include_metadata=True,
    )
    
    # Rerank & format results
    formatted_results = []
    for result in results['matches']:
        formatted_results.append({
            'document_id': result['metadata']['document_id'],
            'chunk_id': result['metadata']['chunk_id'],
            'text': result['metadata']['text'],
            'relevance_score': result['score'],  # 0–1
            'document_date': result['metadata']['created_date'],
            'source': result['metadata']['source_url'],
        })
    
    audit_log.insert({...})
    
    return {
        'status': 'success',
        'results': formatted_results,
        'metadata': {'query_embedding_dim': len(query_embedding)},
    }
```

**Tool: Scenario Calculator**

```python
@lambda_handler(event, context):
    tool_args = event['tool_arguments']
    tenant_id = event['tenant_id']
    
    # Load baseline model
    company_id = tool_args['company_id']
    baseline = redshift.get_company_baseline(company_id)  # LTM financials
    
    # Parse assumptions
    assumptions = {
        'revenue_growth_cagr': float(tool_args['revenue_growth']),  # % per year
        'ebitda_margin_yr3': float(tool_args['ebitda_margin']),     # % of revenue
        'capex_pct_revenue': float(tool_args.get('capex_pct_revenue', 0.03)),
        'tax_rate': float(tool_args.get('tax_rate', 0.21)),
        'debt_paydown': float(tool_args.get('debt_paydown', 0.33 * baseline.total_debt / 3)),  # Paydown over 3 yrs
    }
    
    # Validate assumptions (sanity checks)
    if assumptions['revenue_growth_cagr'] > 0.50 or assumptions['revenue_growth_cagr'] < -0.10:
        return {'status': 'error', 'message': 'Revenue growth assumption unrealistic'}
    
    # Project financials (3 years)
    projections = []
    for year in range(1, 4):
        proj = {
            'year': year,
            'revenue': baseline.revenue * ((1 + assumptions['revenue_growth_cagr']) ** year),
            'ebitda': baseline.revenue * ((1 + assumptions['revenue_growth_cagr']) ** year) * assumptions['ebitda_margin_yr3'],
        }
        proj['capex'] = proj['revenue'] * assumptions['capex_pct_revenue']
        proj['fcf'] = proj['ebitda'] - proj['capex'] - assumptions['tax_rate'] * proj['ebitda']
        projections.append(proj)
    
    # Calculate exit metrics
    exit_ebitda = projections[2]['ebitda']
    exit_multiple = float(tool_args.get('exit_multiple', 9.5))
    exit_value = exit_ebitda * exit_multiple
    
    # Calculate MOIC, IRR
    entry_value = baseline.enterprise_value
    gross_proceeds = exit_value - baseline.total_debt + sum([p['fcf'] for p in projections])
    moic = gross_proceeds / entry_value
    irr = calculate_irr([entry_value] + [projections[0]['fcf'], projections[1]['fcf'], gross_proceeds])
    
    audit_log.insert({...})
    
    return {
        'status': 'success',
        'projections': projections,
        'exit_metrics': {
            'exit_value': exit_value,
            'moic': moic,
            'irr': irr,
        },
    }
```

---

### 5.3 Agent Evaluation & Feedback Loops

#### **Evaluation Framework**

```
Agent Response Evaluated on:

1. CORRECTNESS (Factual Accuracy)
   ├─ Do the numbers match the source data? (automated SQL validation)
   ├─ Is the trend direction correct? (compare to historical patterns)
   └─ Rubric: Exact match (100%), directional match (75%), incorrect (0%)

2. FAITHFULNESS (Alignment with Sources)
   ├─ Are claims supported by cited documents/data?
   ├─ No hallucinations? (LLM confidence vs. actual evidence)
   └─ Rubric: Fully faithful (100%), mostly (75%), hallucination (0%)

3. USEFULNESS (Business Value)
   ├─ Did the insight change the analyst's decision?
   ├─ Was the brief faster than manual analysis?
   ├─ Would the analyst use this again?
   └─ Rubric: 5-star scale (analyst survey)

4. LATENCY / COST
   ├─ Response time <15s? (per SLA)
   ├─ Query cost <$0.05? (per agent call)
   └─ Rubric: Pass/Fail
```

#### **Feedback Loop Architecture**

```
Agent Response
   ↓
Present to Analyst with Confidence Score
   ├─ If confidence >80%: Show "Ready for use"
   └─ If confidence <80%: Show "Analyst review recommended"
   ↓
Analyst Reviews & Provides Feedback
   ├─ "Correct" → +10 points
   ├─ "Mostly correct" → +5 points
   ├─ "Incorrect" → +0 points (or -5 if harmful)
   ├─ "Useful" → +10 points
   ├─ "Not useful" → 0 points
   └─ Free text: "What was good/bad?"
   ↓
Feedback Stored in Aurora (evaluation_feedback table)
   ├─ agent_type, prompt, response, feedback_score, analyst_comment
   ├─ Used to: Retrain prompts, identify edge cases, track quality
   ↓
Weekly Evaluation Dashboard
   ├─ Accuracy by agent type
   ├─ Accuracy by company
   ├─ Usefulness trend
   ├─ Cost per call
   └─ Analyst adoption rate
```

---

## 6. Security & Compliance Architecture

### 6.1 Identity & Access Control (IAM Strategy)

#### **Authentication (Cognito)**

```
Analyst Login
   ↓
Cognito User Pool (SSO via Azure AD / Okta)
   ├─ Multi-factor authentication (MFA)
   ├─ Password policy enforcement
   └─ Session timeout (15 min idle)
   ↓
Cognito User Groups (based on PE firm org structure)
   ├─ group: PE_Analysts_{portfolio_id}
   ├─ group: PE_Finance_{portfolio_id}
   ├─ group: Evergreen_Admin
   └─ group: External_Consultant_{portfolio_id}
   ↓
JWT Token Generated
   ├─ Signed by Cognito
   ├─ Contains: user_id, groups, tenant_id, permissions
   ├─ TTL: 1 hour (access token), 30 days (refresh token)
   └─ Scope: openid, profile, email, aws.cognito.signin.user.admin
```

#### **Authorization (IAM Roles & Policies)**

```
JWT Token → Lambda → Role Assumption (STS)
   ↓
IAM Role (per user group)
   ├─ Role: PE_Analysts_Portfolio_A
   └─ Trust policy:
       Principal: Cognito Identity Provider
       Condition: group = PE_Analysts_Portfolio_A
   ↓
IAM Policies (scoped to portfolio)
   ├─ Redshift:
   │  └─ Action: "redshift:DescribeTableRestoreStatus", "redshift:GetClusterCredentials"
   │     Resource: "arn:aws:redshift:*:*:cluster/redshift-portfolio-a"
   │
   ├─ Lambda:
   │  └─ Action: "lambda:InvokeFunction"
   │     Resource: "arn:aws:lambda:*:*:function:tool-*"
   │
   ├─ S3:
   │  └─ Action: "s3:GetObject", "s3:ListBucket"
   │     Resource: 
   │       - "arn:aws:s3:::data-lake/portfolio-a/*"
   │       - "arn:aws:s3:::data-lake"
   │     Condition: StringLike s3:x-amz-server-side-encryption: "aws:kms"
   │
   ├─ Secrets Manager:
   │  └─ Action: "secretsmanager:GetSecretValue"
   │     Resource: "arn:aws:secretsmanager:*:*:secret:portfolio-a-*"
   │
   └─ Deny Policy (explicit denials):
      └─ Action: "s3:DeleteObject"
         Resource: "*"  // No analyst can delete data
```

#### **Service-to-Service Authentication**

```
Lambda Tool Executor → Redshift
   ├─ Method: IAM database authentication (temporary credentials)
   ├─ IAM DB user role created: "lambda_tool_executor"
   ├─ Trust: Lambda service role can assume this role
   └─ Scope: SELECT only (no UPDATE/DELETE)

Lambda Tool Executor → Pinecone
   ├─ Method: API key (stored in Secrets Manager)
   ├─ Retrieved via: secretsmanager:GetSecretValue
   ├─ Rotated: Every 90 days via Lambda-based automation
   └─ Scope: Query + Upsert (namespace-scoped)

Lambda Tool Executor → Bedrock
   ├─ Method: IAM role assumption
   ├─ Action: "bedrock:InvokeModel", "bedrock:InvokeModelWithResponseStream"
   ├─ Resource: "arn:aws:bedrock:*:*:foundation-model/anthropic.claude-3-*"
   └─ Scope: Inference only (no model creation/modification)
```

---

### 6.2 Data Encryption & Key Management (KMS)

#### **Encryption at Rest**

```
S3 Data Lake
   ├─ Default encryption: KMS
   ├─ KMS key policy:
   │  ├─ Principal: Data ingestion Lambda role
   │  ├─ Action: "kms:Decrypt", "kms:Encrypt", "kms:GenerateDataKey"
   │  ├─ Resource: "arn:aws:kms:*:*:key/data-lake-key"
   │  └─ Condition: Enforced for all PII columns
   └─ Encryption context: {"tenant_id": "...", "purpose": "data_at_rest"}

RDS Aurora
   ├─ KMS encryption enabled (AWS managed key by default, customer managed optional)
   ├─ Automated backups encrypted with same key
   ├─ Multi-AZ replicas encrypted end-to-end
   └─ No unencrypted snapshots

Redshift
   ├─ KMS-based column-level encryption for sensitive columns
   │  ├─ PII: customer_name, email, ssn (if present)
   │  ├─ Financial: account_numbers (masked)
   │  └─ Proprietary: detailed P&L by business unit
   ├─ Transparent encryption at cluster level
   └─ All snapshots encrypted

Secrets Manager
   ├─ Database credentials, API keys, certificates
   ├─ KMS encryption (customer managed key recommended)
   ├─ Automatic rotation every 30 days
   ├─ Audit trail: CloudTrail logs all access
   └─ Access policy: Only specific Lambda roles
```

#### **Encryption in Transit**

```
Analyst Browser → API Gateway
   ├─ Protocol: HTTPS only (TLS 1.2+)
   ├─ Certificate: AWS-managed ACM certificate
   ├─ Cipher suites: Modern, no legacy (RC4, MD5 forbidden)
   └─ HSTS: Enabled (Strict-Transport-Security header)

Lambda → Redshift
   ├─ VPC endpoint for Redshift
   ├─ SSL/TLS connection (Redshift connection parameter)
   ├─ Encryption context validated
   └─ No public internet routing

Lambda → Pinecone
   ├─ HTTPS (TLS 1.2+)
   ├─ Mutual TLS (mTLS) optional (if client cert required)
   └─ API key in Authorization header (never in URL)

Lambda → S3
   ├─ VPC Gateway endpoint (no internet routing)
   ├─ Data transferred via private AWS network
   ├─ Signature V4 signing (integrity verification)
   └─ No unsigned requests allowed (bucket policy enforcement)
```

---

### 6.3 Data Access Control (RLS & Column-Level Security)

#### **Redshift RLS Implementation**

```
CREATE ROLE analyst_portfolio_a;
GRANT SELECT ON fact_financials TO analyst_portfolio_a;

-- RLS Policy: analyst can only see portfolio_a data
CREATE POLICY portfolio_filter ON fact_financials
  FOR SELECT
  TO analyst_portfolio_a
  USING (company_id = 'COMP_A_001' OR company_id = 'COMP_A_002');

-- Column-level masking for sensitive columns
CREATE FUNCTION mask_account_number(account_id VARCHAR)
  RETURNS VARCHAR AS $$
    CASE
      WHEN current_user_id = 'admin' THEN account_id
      ELSE '****' || SUBSTRING(account_id, LENGTH(account_id) - 3)
    END
  $$ IMMUTABLE;

-- Apply masking to queries
CREATE VIEW fact_financials_masked AS
  SELECT
    company_id,
    period,
    mask_account_number(account_id) AS account_id,
    amount,
    -- Internal cost data hidden for non-finance users
    CASE WHEN current_user IN ('finance_team') THEN cost_basis ELSE NULL END AS cost_basis,
    created_at
  FROM fact_financials;
```

#### **Aurora RLS Implementation**

```
-- Row-based isolation via tenant_id column
ALTER TABLE audit_logs
  ADD CONSTRAINT check_tenant_isolation
  CHECK (tenant_id = current_setting('app.tenant_id'));

-- Enable Row Level Security
ALTER TABLE audit_logs ENABLE ROW LEVEL SECURITY;

-- Policy: analysts see only their portfolio's audit logs
CREATE POLICY audit_log_isolation ON audit_logs
  FOR SELECT
  USING (tenant_id = current_setting('app.tenant_id'));

-- On connection, set session variable
SET app.tenant_id = 'portfolio_a';

-- Query now filtered automatically
SELECT * FROM audit_logs;  -- Only returns rows where tenant_id = 'portfolio_a'
```

---

### 6.4 Auditing & Compliance Logging

#### **Comprehensive Audit Trail**

```
EVERY action logged to Aurora (audit_logs table):

Column:                 Description:
─────────────────────────────────────────────────────────────────
execution_id            UUID (unique for each API call)
timestamp               When action occurred
user_id                 Who performed the action
tenant_id               Which portfolio
action_type             'query_executed', 'agent_response', 'approval', 'data_modified'
resource_name           What was accessed (table, document, metric)
resource_id             Specific resource (company_id, fact_table, etc.)
access_level            'READ', 'WRITE', 'DELETE'
parameters              Input parameters (sanitized, no PII)
result_status           'success', 'unauthorized', 'error'
result_summary          High-level outcome (for READ: row count; for WRITE: records modified)
ip_address              Source IP (from API Gateway)
user_agent              Browser/client info
source_role             IAM role used
mfa_verified            Was MFA challenge passed?
data_classification     'public', 'internal', 'confidential', 'pii'
duration_ms             How long the operation took
estimated_cost_usd      Compute/query cost (for billing)
lineage_info            If a query, which tables/columns queried
error_message           If failed, error details (sanitized)
remediation_action      If unauthorized, what was denied?

Index: (tenant_id, timestamp, user_id, action_type)
Retention: 7 years (compliant with SOC 2 requirements)
```

#### **CloudTrail Logging (Control Plane)**

```
AWS CloudTrail → S3 bucket (audit-logs-{account-id})
   ├─ Logs all API calls to AWS services
   ├─ Captures:
   │  ├─ IAM role assumptions
   │  ├─ KMS key usage
   │  ├─ S3 bucket policy changes
   │  ├─ Secrets Manager access
   │  ├─ Lambda invocations (summary)
   │  └─ RDS/Redshift instance changes
   ├─ Multi-AZ log aggregation
   ├─ CloudTrail event logs encrypted (KMS)
   └─ Integrity validation (digest files every hour)

Queries on CloudTrail (via Athena):
   └─ "List all times portfolio_a data was accessed outside business hours"
   └─ "Show all IAM role changes in the last 7 days"
   └─ "Detect unauthorized attempts to access different portfolio"
```

---

### 6.5 Sensitive Data Handling & PII

#### **Data Classification & Masking**

```
PII Data (if present in portfolio data):
   ├─ Customer names, emails, phone numbers
   ├─ Employee SSNs, bank account numbers (if HR/payroll data included)
   ├─ Supplier tax IDs, banking details
   ├─ Remediation: Tokenize, hash, or exclude from data lake

Proprietary Financial Data (always present):
   ├─ Detailed revenue by customer / contract
   ├─ Detailed costs by supplier / project
   ├─ Detailed headcount by geography / skill
   ├─ Remediation: Aggregated views; granular access via RLS

Compliance:
   ├─ GDPR (if EU customers): Implement "right to be forgotten" (data deletion)
   ├─ CCPA (if CA customers): Implement data request export
   ├─ HIPAA (if healthcare portfolios): PHI flagged, encryption required
   ├─ SOX (if public company): Financial audit trails immutable

Implementation (DLP = Data Loss Prevention):
   ├─ S3 Object Lambda: Intercept queries, apply masking on-the-fly
   ├─ Redshift Spectrum: Column-level redaction for sensitive columns
   ├─ DynamoDB Encryption: All items encrypted with per-partition keys
   └─ Lambda Environment: Scrub PII from logs before CloudWatch ingestion
```

---

## 7. Observability & Reliability Patterns

### 7.1 Observability Three Pillars

#### **1. Logs (CloudWatch Logs)**

```
Log Groups (organized by function):
├─ /aws/lambda/tool-executor
├─ /aws/lambda/data-ingestion
├─ /aws/lambda/agent-orchestrator
├─ /aws/redshift/queries
├─ /aws/rds/aurora/error-log
├─ /aws/bedrock/api-calls
└─ /application/audit-trail

Log Format (structured JSON):
{
  "timestamp": "2025-01-24T15:30:45.123Z",
  "level": "INFO",
  "service": "tool-executor",
  "trace_id": "550e8400-e29b-41d4-a716-446655440000",
  "span_id": "span-123",
  "tenant_id": "portfolio_a",
  "user_id": "analyst-001",
  "message": "SQL query executed successfully",
  "query_name": "get_metric_revenue",
  "duration_ms": 245,
  "row_count": 156,
  "cost_usd": 0.015,
  "error": null
}

Log Retention: 30 days (hot), 1 year (Glacier archive)
Log Streaming: Real-time to Splunk (optional, for advanced analytics)
```

#### **2. Metrics (CloudWatch Metrics + Custom Metrics)**

```
AWS Native Metrics (auto-collected):
├─ Lambda: Invocations, Duration, Errors, Throttles, Concurrent Executions
├─ RDS Aurora: CPUUtilization, DatabaseConnections, QueryLatency, Replication Lag
├─ Redshift: QueryDuration, QueryQueueLength, CPULoad
├─ S3: NumberOfObjects, BucketSize, 4xxErrors, 5xxErrors
├─ API Gateway: Count, Latency (p50, p95, p99), 4xx/5xx errors
└─ Bedrock: InvocationCount, ModelLatency, InputTokens, OutputTokens

Custom Metrics (application-defined):
├─ agent_response_latency: Time from query to first token
├─ agent_accuracy_score: Manual feedback from analysts (0–100)
├─ agent_cost_per_execution: USD spent on LLM inference + tool calls
├─ data_freshness_lag: Time since last successful refresh (by table)
├─ tenant_query_volume: Number of queries per tenant per hour
├─ cross_tenant_error_rate: Percentage of unauthorized access attempts
├─ metric_lineage_cache_hit_rate: Percentage of cached vs. recomputed metrics

Emit via:
   └─ CloudWatch PutMetricData API (or Python boto3 client)

Sampling: 
   ├─ High-volume metrics: 1-minute resolution (aggregate)
   ├─ Low-volume metrics: 1-second resolution (detailed)
```

#### **3. Traces (X-Ray)**

```
X-Ray Service Map:
   User Browser
      ↓ (HTTP)
   API Gateway
      ↓ (Lambda invoke)
   Lambda (Router)
      ├─→ Bedrock Agent Core (HTTP call)
      │      ↓ (tool invoke)
      │   Lambda (SQL Tool)
      │      ↓ (JDBC)
      │   Redshift
      │      ↓ (result)
      │   Lambda (tool executor returns)
      │      ↓
      │   Bedrock (continues reasoning)
      │
      ├─→ Bedrock (synthesize response)
      │
      └─→ Lambda (formatter)
         ↓ (DynamoDB write)
      DynamoDB
         ↓ (response)
   API Gateway
      ↓ (HTTP)
   User Browser

Trace Data Captured:
├─ Service map (nodes: AWS services, edges: calls)
├─ Latency breakdown (percentage time in each service)
├─ Errors and exceptions (with stack traces)
├─ Annotations (tenant_id, user_id, agent_type)
├─ Metadata (query name, data volume, cost)
└─ Sampling rate: 10% of requests (or all if error)
```

---

### 7.2 Alerting & Runbooks

#### **Alerts (via CloudWatch Alarms → SNS → Teams/Slack)**

```
CRITICAL Alerts (immediate page on-call):
├─ Data pipeline failed (no data refreshed in >6 hours)
│  └─ Runbook: Check Glue job logs, retry, notify data SME
│
├─ Agent success rate <95%
│  └─ Runbook: Check Bedrock API, tool executor errors, rollback recent code
│
├─ Cross-tenant data access detected (RLS bypass)
│  └─ Runbook: LOCKDOWN: Kill sessions, audit logs, notify security
│
└─ >1000 API errors per minute (DDoS / outage)
   └─ Runbook: Enable WAF, scale API Gateway, fail over to standby

HIGH Alerts (page within 30 minutes):
├─ Agent latency p95 >30 seconds
│  └─ Runbook: Check Redshift queue, add provisioned concurrency, cache analysis
│
├─ Data freshness lag >1 hour
│  └─ Runbook: Check incremental ETL, Glue job performance, DB connections
│
└─ Cost per query >$1.00 (anomaly)
   └─ Runbook: Profile slow queries, identify table scans, optimize

MEDIUM Alerts (notify via email):
├─ Vector store (Pinecone) sync lag >30 minutes
│  └─ Runbook: Retry embedded document ingestion
│
├─ Secrets Manager rotation failed
│  └─ Runbook: Manual rotation, update connections
│
└─ Unused Lambda functions detected (cold pool exceeding limit)
   └─ Runbook: Reduce reserved concurrency or enable provisioned concurrency
```

---

### 7.3 Reliability Patterns & SLO/SLI Framework

#### **Service Level Objectives (SLOs)**

```
Primary SLOs (negotiated with PE firm):

1. Availability (Uptime)
   ├─ Target: 99.5% monthly uptime (< 3.6 hours downtime/month)
   ├─ Measured: Time API Gateway responds with HTTP 200 (excluding client errors)
   ├─ Exclusion: Scheduled maintenance, client-caused issues (invalid input)
   ├─ Error Budget: 21.6 hours per quarter (for rolling updates, testing)

2. Agent Latency (Response Time)
   ├─ Target: p95 latency ≤ 15 seconds (from user query to first token)
   ├─ Measured: API Gateway timestamp to Lambda response timestamp
   ├─ Exclusion: Bedrock throttling (if API rate limit hit, not our fault)
   ├─ SLI baseline: 95th percentile across all agents

3. Data Freshness
   ├─ Target: ≤4 hour max lag from source system to curated layer
   ├─ Measured: MAX(current_time - data_as_of_timestamp) per table
   ├─ SLI baseline: >95% of tables <4 hours old
   ├─ Allows: 5% of tables can be stale (e.g., low-frequency feeds)

4. Query Accuracy
   ├─ Target: >95% agent responses rated "correct" by analysts
   ├─ Measured: Analyst feedback score per response
   ├─ Exclusion: Requests with insufficient context (analyst must clarify)
   ├─ Improvement loop: <1% error rate → no action, 1-5% → investigate, >5% → rollback

5. Disaster Recovery
   ├─ RTO (Recovery Time Objective): <4 hours (restore from backup)
   ├─ RPO (Recovery Point Objective): <1 hour (data loss)
   ├─ Tested: Monthly DR drills
```

#### **Error Budget Management**

```
Monthly Error Budget Allocation:
Total available: 99.5% uptime = 3.6 hours downtime

Spending Error Budget:
├─ 1 hour: Scheduled maintenance (Redshift cluster upgrade)
├─ 1 hour: Prod code deploy (canary + blue-green)
├─ 0.5 hour: Incident response buffer
├─ 1.1 hours: Reserved for unplanned (this is the error budget)

If we exhaust error budget before month-end:
   └─ Freeze deploys (code change only if emergency hotfix)
   └─ Reduce features (disable non-critical agents)
   └─ Focus on reliability (fix known issues, perf optimization)

Tracking (Dashboard in CloudWatch):
   └─ X.Y hours remaining in error budget (updated hourly)
   └─ Incidents consuming budget (with incident IDs)
   └─ Forecast (if trend continues, will we overrun?)
```

---

## 8. Knowledge Management & RAG Pipeline

### 8.1 Document Ingestion & Embedding

```
Document Sources (per tenant):
├─ Annual reports (PDF)
├─ Management presentations (PowerPoint → PDF)
├─ Board packages (quarterly)
├─ SEC filings (10-K, 10-Q, 8-K)
├─ Industry research reports
├─ Deal memos (IC memos, post-mortems)
├─ Internal notes (uploaded by analysts)
└─ External news / analyst reports (optional)

Ingestion Workflow:
1. User uploads document to S3 (s3://knowledge-base/{tenant}/{doc_type}/{date}/{filename})
   └─ Triggers S3:ObjectCreated event
   
2. Lambda (document-ingester) triggered
   ├─ Download file from S3
   ├─ Extract text (PDF → text via textract or pdfplumber)
   ├─ Detect language, validate encoding
   ├─ Log metadata: tenant_id, doc_id, source_url, upload_date, file_size
   └─ Store in Aurora (documents table)

3. Chunking (semantic splitting)
   ├─ Strategy: Sentence-level splits, chunk size 500 tokens, overlap 100 tokens
   ├─ Preserve headers/structure (e.g., "Section 2.1 | Revenue Recognition")
   ├─ Generate chunk_id = f"{doc_id}:{chunk_index}"
   └─ Store metadata: chunk_id, parent_doc_id, start_position, end_position, embedding_status

4. Embedding
   ├─ Batch job: Call Bedrock embeddings API (or OpenAI API)
   ├─ Model: Bedrock Titan Text Embeddings or Anthropic embeddings
   ├─ Dimension: 1536 (for Bedrock Titan)
   ├─ Cost: ~$0.10 per million tokens
   └─ Store embedding vector in DynamoDB or Pinecone (with tenant namespace)

5. Index in Vector Store (Pinecone)
   ├─ Namespace: {tenant_id} (isolation)
   ├─ Upsert vectors with metadata:
   │  ├─ id: chunk_id
   │  ├─ vector: [1536 dimensions]
   │  ├─ metadata:
   │  │  ├─ doc_id, doc_type, tenant_id
   │  │  ├─ text: first 500 chars of chunk (for display)
   │  │  ├─ source_url: S3 location
   │  │  ├─ ingestion_date: ISO timestamp
   │  │  └─ document_date: extracted from document metadata
   │  └─ sparse_vector: (optional) BM25 for hybrid search
   └─ Index building: ~1M docs takes 10–15 min (parallelized)

Refresh Schedule:
   ├─ New documents: On-upload (immediate)
   ├─ Document updates: Weekly re-index
   ├─ Embedding model update: Quarterly (re-embed entire corpus if new model released)
```

### 8.2 RAG Retrieval & Synthesis

```
User Query:
"What are the key risks mentioned in the latest board deck?"

Step 1: Query Encoding
   ├─ Embed query text using same model as corpus
   ├─ Vector dim: 1536
   └─ Embedding: [0.123, -0.456, ...]

Step 2: Vector Search (Pinecone)
   ├─ Query:
   │  {
   │    "vector": [0.123, -0.456, ...],
   │    "namespace": "{tenant_id}",
   │    "top_k": 10,
   │    "filter": {
   │      "doc_type": "board_deck",
   │      "document_date": {"$gte": "2025-01-01"}  # Recent only
   │    },
   │    "include_metadata": true
   │  }
   └─ Results (ranked by cosine similarity):
      ├─ Chunk 1: "Risk: Supply chain disruption..." (score: 0.87)
      ├─ Chunk 2: "Competitive pressure from..." (score: 0.84)
      ├─ Chunk 3: "Regulatory changes..." (score: 0.81)
      └─ ... (up to 10)

Step 3: Reranking (Optional)
   ├─ Apply cross-encoder to rerank (if latency budget allows)
   ├─ Cross-encoder model: More accurate but slower
   ├─ Re-rank top 10 → return top 5 for LLM context
   └─ Result: Higher precision

Step 4: Context Assembly
   ├─ Combine top-K chunks into context window:
      {
        "query": "What are the key risks mentioned in the latest board deck?",
        "context": [
          {
            "chunk": "Risk: Supply chain disruption in India...",
            "source": "Board Deck Q1 2025",
            "date": "2025-01-22",
            "url": "s3://knowledge-base/COMP123/board_deck/2025-01-22/q1_board_pkg.pdf#page=15"
          },
          ...
        ]
      }
   └─ Total context: ~2000 tokens (leaves room for LLM reasoning)

Step 5: LLM Synthesis
   ├─ Prompt template:
      """
      You are a financial analyst assistant. Based on the provided documents,
      answer the user's question. Cite your sources.
      
      Context:
      {context}
      
      User Question: {query}
      
      Answer (cite sources):
      """
   └─ LLM generates response with citations

Step 6: Output Formatting
   ├─ Extract citations from LLM response
   ├─ Link citations to source documents (S3 URLs)
   ├─ Format: Markdown with footnotes
   └─ Example:
      "Key risks include supply chain disruption[1], competitive pressure[2],
       and regulatory changes[3]. Supply chain risk is most acute in India
       operations, which represent 25% of revenue[1]."
      
      [1] Board Deck Q1 2025, Page 15
          https://s3.amazonaws.com/.../q1_board_pkg.pdf
      [2] Board Deck Q1 2025, Page 18
      [3] Annual Report 2024, Section 3.2
```

---

## 9. Multi-Tenancy & Isolation Strategy

### 9.1 Tenant Isolation Model

```
HARD ISOLATION (Default):

Tenant A Data:
├─ S3 prefix: s3://data-lake/tenant-a/*
├─ Redshift schema: tenant_a_curated
├─ RDS Aurora schema: tenant_a_audit
├─ Pinecone namespace: tenant-a
└─ IAM role: tenant-a-analytics-role

Tenant B Data:
├─ S3 prefix: s3://data-lake/tenant-b/*
├─ Redshift schema: tenant_b_curated
├─ RDS Aurora schema: tenant_b_audit
├─ Pinecone namespace: tenant-b
└─ IAM role: tenant-b-analytics-role

Isolation Mechanisms:

1. Network Isolation (Optional, Stage 2)
   ├─ VPC per tenant (if compliance requires)
   ├─ Or: Single VPC with security groups per tenant
   └─ Default: Shared VPC with tag-based enforcement

2. Compute Isolation (Lambda)
   ├─ Lambda execution role scoped to tenant resources
   ├─ Environment variable: TENANT_ID (set at invocation time)
   ├─ All database queries filtered by tenant_id
   └─ No cross-tenant Lambda invocations

3. Storage Isolation (S3 + RDS)
   ├─ S3 bucket policy restricts to tenant prefixes
   ├─ RDS: RLS enforced via session variable
   ├─ Redshift: Schema-level permissions + row filters
   └─ Pinecone: Namespace isolation

4. Authentication Isolation (Cognito)
   ├─ User groups bound to tenants (Cognito group: PE_Analysts_TenantA)
   ├─ Cognito role mapping → IAM role (tenant-specific)
   ├─ Users cannot modify group membership (read-only)
   └─ Cross-tenant access: Denied at IAM layer

5. Query-Time Isolation
   ├─ Every query/tool-call includes tenant_id parameter
   ├─ Tenant_id validated against user's Cognito groups
   ├─ Query rewritten to include WHERE tenant_id = X
   └─ Example (Redshift):
      SELECT * FROM fact_financials
      WHERE tenant_id = 'tenant_a'  /* Always enforced */
      AND company_id = 'COMP_A_001'  /* User specified */
```

### 9.2 Blast Radius & Blast Containment

```
Scenario: Malicious SQL query (e.g., DELETE * FROM fact_financials)

Protection Layer 1: Tool Validation
   └─ Query must match approved template
   └─ No DELETE/UPDATE allowed (only SELECT)
   └─ Execution prevented; returns error

Protection Layer 2: IAM Policy
   └─ Lambda tool executor role has s3:GetObject, redshift:DescribeTable
   └─ Does NOT have redshift:ModifyTable, s3:DeleteObject
   └─ Redshift user (lambda_tool_executor) has SELECT-only permission
   └─ Deletion prevented at database layer

Protection Layer 3: Row-Level Security
   └─ WHERE tenant_id = 'tenant_a' (auto-appended)
   └─ Even if someone bypassed tool validation, still isolated
   └─ Can only affect tenant_a rows, not other tenants

Protection Layer 4: Backup & Recovery
   └─ S3 versioning enabled (can restore any object)
   └─ Redshift automated backups (hourly, retained 35 days)
   └─ RDS Aurora continuous backup (RPO <1 minute)
   └─ Time-to-restore: ~15 min

Net Result:
   └─ Attack surface minimal
   └─ Blast radius contained to single tenant
   └─ Recovery possible in <1 hour
```

---

## 10. Performance & Scalability Considerations

### 10.1 Query Performance Optimization

#### **Redshift Query Tuning**

```
Schema Design (Star Schema):
├─ Fact table: fact_financials (immutable, sorted by company_id + period)
│  ├─ Columns: company_id, period_id, account_id, amount, currency, created_at
│  ├─ Sort key: (company_id, period_id)  /* Most common query filter */
│  ├─ Distribution: DISTSTYLE KEY DISTKEY (company_id)  /* Collocate by tenant */
│  └─ Size: ~500GB per year (5 companies × 100 tables × 20 periods × 5 years)
│
├─ Dimension tables: dim_company, dim_account, dim_period, dim_currency
│  ├─ Small (millions of rows), copied to all nodes
│  └─ DISTSTYLE ALL (broadcast join strategy)
│
└─ Materialized views (aggregated):
   ├─ portfolio_benchmark: (company_id, metric_name, value, period)
   │  └─ Refreshed hourly (takes ~2–3 min)
   ├─ company_trends: (company_id, metric, period, value, yoy_growth)
   │  └─ Refreshed hourly
   └─ Segment_analysis: (company_id, segment, metric, value)
      └─ Refreshed daily (lower frequency)

Query Execution Strategy:

Analyst Query: "Give me EBITDA margin trend for Company A over last 12 months"

Optimized Execution:
1. Check if query can be answered from materialized view (company_trends)
   └─ YES → Query MV (milliseconds) rather than raw fact table (seconds)
   
2. If not in MV, execute against fact table:
   SELECT
     period,
     SUM(amount) FILTER (WHERE account_id IN (revenue_accounts)) / 
     SUM(amount) FILTER (WHERE account_id IN (cogs_accounts)) AS ebitda_margin
   FROM fact_financials
   WHERE company_id = 'COMP_A_001'
     AND period BETWEEN '2024-01-01' AND '2025-01-01'
   GROUP BY period
   ORDER BY period;
   
   Execution Plan:
   └─ Step 1: Filter on company_id (uses sort key) → 1M rows
   └─ Step 2: Filter on period (range scan) → 50K rows
   └─ Step 3: Hash aggregate (12 groups) → Result
   
   Expected latency: <2 seconds (on 2-node Redshift)

3. Cache result in DynamoDB for 1 hour:
   Key: "trend_COMP_A_001_ebitda_margin_12m"
   Value: {"periods": [...], "values": [...]}
   TTL: 3600 seconds
   
   Subsequent queries answered from cache (<50ms)
```

#### **Join Optimization (Colocation)**

```
Problem: Joining fact_financials (500GB) with dim_account (100MB)
   └─ Default: Shuffle join (redistribute across cluster) → slow

Solution: Distribution colocation
   ├─ Fact table DISTKEY (company_id)
   ├─ Dim_company also DISTKEY (company_id)
   └─ Join on company_id stays local (no shuffle needed)
   
   Result: 10–50x faster join

Example:
SELECT
  f.company_id,
  f.period,
  a.account_name,
  f.amount
FROM fact_financials f
JOIN dim_account a ON f.account_id = a.account_id
WHERE f.company_id = 'COMP_A_001';

Execution:
└─ No redistribute needed (fact & dim colocated on same node)
└─ Latency: <500ms for 1M rows
```

---

### 10.2 Lambda & Concurrency Management

#### **Lambda Concurrency Tuning**

```
Architecture:
└─ API Gateway invokes Lambda function

Concurrency Settings:

1. Unreserved Concurrency (default):
   ├─ AWS account quota: 1000 concurrent executions
   ├─ Shared across all functions
   ├─ Throttling if total exceeds 1000
   └─ Risk: Spike in tool-executor overwhelms other functions

2. Reserved Concurrency (recommended):
   ├─ tool-executor-lambda: 500 reserved
   │  └─ 500 concurrent executions guaranteed
   │  └─ Additional requests throttled if >500
   ├─ agent-orchestrator-lambda: 100 reserved
   │  └─ 100 guaranteed
   ├─ data-ingestion-lambda: 50 reserved
   └─ Remaining: 350 shared (for new functions)

3. Provisioned Concurrency (for cold start elimination):
   ├─ tool-executor-lambda: 100 provisioned
   │  └─ Keep 100 instances warm (always ready)
   │  └─ Cost: ~$0.015/hour per instance (~$3.65/month per instance)
   │  └─ 100 instances = ~$365/month
   │  └─ Benefit: Eliminate cold starts for first 100 concurrent requests
   │
   └─ Worth it if:
      └─ Latency SLA <15s AND expecting 100+ concurrent requests/sec

Burst Capacity:
   ├─ AWS allows temporary burst above reserved concurrency
   ├─ Burst pool: ~500 additional instances (temporary, next 1–2 min)
   └─ Useful for handling traffic spikes without throttling

Auto-scaling:
   ├─ Target tracking auto-scaling: Keep avg utilization 70%
   ├─ Reserved concurrency increases from 500 → 750 → 1000 if sustained >70%
   └─ Decreases after 5 min of <40% utilization
```

---

### 10.3 Scaling Patterns (MVP to Production)

#### **Bottleneck Analysis & Scaling Strategy**

```
MVP (3–5 companies, <50 concurrent analysts):
├─ Redshift: 2-node cluster (sufficient for <100GB curated data)
├─ RDS Aurora: Single-AZ (t3.medium, 4GB RAM)
├─ Lambda: Reserved concurrency 100 (auto-scale to 200 if needed)
├─ Pinecone: Standard pod (1 replica)
└─ Estimated cost: ~$5K/month

Growth Phase (10–20 companies, <200 concurrent analysts):
├─ Redshift: Expand to 4-node cluster (add capacity)
│  └─ Estimated cost: $10K/month
├─ RDS Aurora: Multi-AZ (r5.large, scale to 3 replicas if read-heavy)
│  └─ Estimated cost: $3K/month
├─ Lambda: Reserved concurrency 500
│  └─ Cost: ~$50/month (reserved is cheap vs. on-demand)
├─ Pinecone: Standard pod, 3–5 replicas
│  └─ Estimated cost: $2K/month (scales with dimension count)
└─ Estimated total cost: ~$20K/month

Scaling Tipping Points:

Tipping Point 1: Redshift Query Latency >5s (avg)
   ├─ Trigger: Alert when p95 latency >10s
   ├─ Solution: Add nodes (2 → 4 → 6)
   └─ Time-to-scale: ~15–30 min (minimal downtime)

Tipping Point 2: Lambda Throttling (requests rejected)
   ├─ Trigger: Alert if throttle count >100/min
   ├─ Solution: Increase reserved concurrency
   └─ Time-to-scale: Immediate (no restart needed)

Tipping Point 3: Vector Search Latency >3s
   ├─ Trigger: Alert when p95 latency >5s
   ├─ Solution: Add Pinecone replicas (3 → 5 → 10)
   └─ Time-to-scale: ~5–10 min

Tipping Point 4: Agent Response Latency >30s (p95)
   ├─ Trigger: Alert when p95 >60s
   ├─ Solution: Optimize agent loop (parallel tool calls, caching)
   └─ Time-to-scale: Deploy code change (~10 min)
```

---

## 11. Operational Readiness & DR/HA

### 11.1 Disaster Recovery Plan

#### **Failure Scenarios & Mitigation**

```
SCENARIO 1: Redshift Cluster Failure (entire cluster down)
RTO: <2 hours | RPO: <30 min

Recovery Plan:
1. Restore from automated backup:
   └─ Redshift retains 35-day backup history (hourly snapshots)
   └─ Command: aws redshift restore-from-cluster-snapshot --snapshot-id <snapshot>
   └─ Time: ~15–30 min (depends on data size)

2. Verify data integrity:
   └─ Run reconciliation queries
   └─ Compare fact table row counts to source system
   └─ Confirm metric values match expectations

3. Resume operations:
   └─ Update DNS/connection strings to point to restored cluster
   └─ Resume agent operations

Prevention:
   ├─ Multi-AZ deployment (not available for Redshift, alternative: RA3 nodes)
   ├─ Automated backup to S3 (daily, retained 30 days)
   └─ Read replicas in different region (manual failover)
```

```
SCENARIO 2: RDS Aurora Multi-AZ Failover
RTO: <2 min (automatic) | RPO: <1 min

Behavior:
   ├─ Primary node fails → Automatic failover to standby
   ├─ Application connection: Old endpoint still works (DNS auto-updated)
   ├─ Data loss: None (synchronous replication)
   └─ Impact: <1 min of unavailability

Recovery:
   ├─ Automated, no manual intervention needed
   ├─ Monitor CloudWatch for failover event
   └─ Review logs for root cause
```

```
SCENARIO 3: S3 Data Loss (accidental deletion or corruption)
RTO: <30 min | RPO: 24 hours

Prevention:
   ├─ S3 versioning enabled (keep 30-day history)
   ├─ S3 Object Lock (optional, for compliance: immutable for X days)
   ├─ Cross-region replication to backup S3 bucket (RPO <15 min)
   └─ Lifecycle policy: Archive to Glacier after 90 days

Recovery:
   ├─ If recent deletion: Restore from S3 versioning
   ├─ If older deletion: Restore from Glacier archive
   ├─ If corruption: Restore from cross-region replica
   └─ Time: 5–30 min depending on data size
```

```
SCENARIO 4: KMS Key Unavailable (encryption key inaccessible)
RTO: <1 hour | RPO: None (data not lost, just inaccessible)

Prevention:
   ├─ KMS key is AWS-managed (automatic backup by AWS)
   ├─ Replicate KMS key to backup region (manual setup)
   ├─ Multi-region backup: Key replicated, always accessible
   └─ No recovery needed (should not happen with AWS-managed keys)

Monitoring:
   ├─ Alert if KMS key access fails
   ├─ Regularly test encryption/decryption operations
```

---

### 11.2 Change Management & Deployment Strategy

#### **Safe Deployment Workflow**

```
Code Change (Agent Improvement, Lambda Function Update)

Step 1: Development & Testing
   ├─ Developer creates feature branch (git)
   ├─ Unit tests + integration tests pass (CI/CD)
   ├─ Code review (2 approvals required)
   └─ Merge to main branch

Step 2: Automated Build & Artifact Creation
   ├─ CI/CD pipeline triggered
   ├─ Build Lambda package
   ├─ Run security scan (bandit for Python, etc.)
   ├─ Upload to S3 artifact store
   └─ Generate artifact tag (git commit SHA)

Step 3: Deployment to Staging (Pre-Production)
   ├─ Automated deploy to staging environment
   ├─ Run smoke tests (synthetic monitors)
   ├─ Run performance benchmarks (compare latency to baseline)
   ├─ Alert if regression >10% latency
   └─ Wait for manual sign-off

Step 4: Production Deployment (Canary + Blue-Green)
   ├─ Canary Phase (5% of traffic):
   │  ├─ Route 5% of incoming requests to new version
   │  ├─ Monitor error rate, latency, cost
   │  ├─ Wait 15 minutes, review metrics
   │  └─ If error rate >1% or latency >150% baseline → Automatic rollback
   │
   ├─ Ramp Phase (25% of traffic):
   │  ├─ Route 25% to new version
   │  ├─ Monitor for 15 minutes
   │  └─ If OK → Continue
   │
   ├─ Full Rollout (100% of traffic):
   │  ├─ Route all traffic to new version
   │  ├─ Keep old version running (fast rollback)
   │  └─ Monitor for 1 hour
   │
   └─ Finalize:
      ├─ After 1 hour stable → Stop old version
      ├─ Mark release as complete in deployment log
      └─ Notify team (via Slack)

Step 5: Observability & Metrics Review
   ├─ Dashboard: Compare metrics (error rate, latency, cost) pre vs. post deploy
   ├─ Alert: If any metric degrades significantly
   └─ Incident: If critical, trigger runbook

Rollback Plan (if issues detected):
   ├─ Automatic: If error rate >5% during canary/ramp phase
   ├─ Manual: Click "Rollback" button in deployment UI
   ├─ Time: <2 min (switch traffic back to old version)
   └─ Recovery: 100% automatic; analyst-facing impact minimal
```

---

## 12. Cost Optimization & Resource Planning

### 12.1 Cost Breakdown & Forecast

#### **Monthly Cost Estimate (MVP: 5 Companies, 50 Concurrent Analysts)**

```
Service                          Unit           Monthly Cost    Annual Cost
─────────────────────────────────────────────────────────────────────────
COMPUTE
Lambda (tool executor + agents)   1M invocations ~$800            ~$9,600
Bedrock API (Claude inference)    1M input tokens ~$3,000         ~$36,000
                                  1M output tokens~$15,000        ~$180,000

STORAGE
S3 (data lake)                    1TB data       ~$25             ~$300
RDS Aurora (Aurora storage)       100GB data     ~$25             ~$300
Redshift (cluster storage)        500GB data     ~$50             ~$600

DATABASE
RDS Aurora (db.t3.medium)         2-node HA      ~$600            ~$7,200
Redshift (2-node cluster)         2 nodes        ~$2,000          ~$24,000
Pinecone (vector embeddings)      1M vectors     ~$2,000          ~$24,000

NETWORKING & DATA TRANSFER
Data transfer (out)               10GB/month     ~$100            ~$1,200
VPC endpoints                     5 endpoints    ~$10             ~$120
API Gateway                       1M requests    ~$35             ~$420

SECURITY & COMPLIANCE
KMS encryption                    1 key          ~$1/month        ~$12
Secrets rotation automation       N/A            Included         Included
CloudTrail logging                N/A            ~$5              ~$60

MONITORING & OBSERVABILITY
CloudWatch Logs                   100GB/month    ~$50             ~$600
CloudWatch Metrics                100 metrics    ~$10             ~$120
X-Ray tracing                     1M traces      ~$30             ~$360

MISCELLANEOUS
NAT Gateway data processing       10GB/month     ~$5              ~$60
Support (Business plan)           N/A            ~$500            ~$6,000

TOTAL (Monthly)                                  ~$24,000         ~$290,000

Per-Company Cost (5 companies)                   $4,800/month
Per-Analyst Cost (50 analysts)                   $480/analyst/month
Per-Query Cost (1M queries/month)                $0.024/query
```

### 12.2 Cost Optimization Strategies

```
1. Reserved Capacity (Save 30–50%)
   ├─ RDS: Convert db.t3.medium on-demand → 1-year reserved = ~40% savings
   ├─ Redshift: Convert 2-node cluster on-demand → 1-year reserved = ~40% savings
   ├─ Lambda: Reserved concurrency tier (no savings, but guaranteed capacity)
   └─ Estimated savings: ~$3K/month → Total cost $21K/month

2. Lambda Optimization
   ├─ Increase memory to 3GB (128GB concurrency increase)
   │  └─ Cost: Same (you pay for 3GB × 15min), but executes faster
   ├─ Result: Fewer invocations needed to process same workload
   ├─ ROI: Break-even if execution time reduces by >20%
   └─ Savings: ~$200–500/month

3. Redshift Column Compression
   ├─ Use Redshift encoding (RUNLENGTH, BYTEDICT, MOSTLY8)
   ├─ Reduce storage by 50–80%
   ├─ Result: Fewer nodes needed, faster queries
   └─ Savings: ~$1K/month (downsize cluster)

4. Query Result Caching (DynamoDB)
   ├─ Cache metric queries (expiry: 1–4 hours)
   ├─ Repeat queries (80% cache hit rate expected)
   ├─ Result: Fewer Redshift queries needed
   └─ Savings: ~$500–1K/month

5. Pinecone Pod Downsize
   ├─ Monitor actual vector dimension usage
   ├─ If not using 1.5M vectors, downsize to smaller pod
   ├─ Cost: Tiered by pod type
   └─ Savings: ~$500/month (if downsize pod)

6. Data Lifecycle (S3 to Glacier)
   ├─ Move raw data >30 days old to Glacier (90% cheaper storage)
   ├─ Keep hot data in S3 Standard
   ├─ Archive older data (1+ year) to Deep Archive (95% cheaper)
   └─ Savings: ~$20/month (small, but cumulative)

7. Lambda Right-Sizing
   ├─ Profile tool executor latency at different memory levels
   ├─ Find optimal memory (not too high = wasting money)
   ├─ E.g., 1GB memory = 100ms latency, 3GB memory = 90ms latency
   │  Cost difference: $0.0000167 per GB-second
   │  If 10ms savings not worth 3x cost → Stick with 1GB
   └─ Savings: ~$200/month (careful tuning)

Total Optimization Savings: ~$5K/month → Bring total to $19K/month

With Stage 2 expansion (20 companies, 200 analysts):
   └─ Projected cost: ~$60–80K/month (economies of scale reduce per-company cost)
```

---

## 13. MVP to Production Roadmap

### 13.1 Phase-Gate Approach (90-Day MVP)

```
MVP PHASE (Days 0–90): Prove Value & Establish Baseline

PHASE 0 (Days 1–10): Mobilization & Discovery
Deliverables:
├─ Solution blueprint (architecture diagram)
├─ Data inventory (sources, schemas, CoA structures)
├─ Scope agreement (3–5 companies, core metrics)
├─ Team assignments (Evergreen architect, engineers, data SMEs)
└─ Infrastructure setup (AWS account, VPC, IAM roles, secrets)

PHASE 1 (Days 11–30): Data Foundation
Deliverables:
├─ S3 landing zone (raw) with Glue ingestion running
├─ RDS Aurora schema (metadata + audit logs)
├─ First canonical CoA mapping (1 company)
├─ Redshift curated schema (fact_financials, dim_tables)
├─ Initial Power BI dashboard (portfolio overview)
└─ SLA monitoring (data freshness, ingestion success rate)

PHASE 2 (Days 31–60): Multi-Tenant Unification & Agents v0
Deliverables:
├─ Multi-company data unification (3–5 companies live)
├─ Diligence Agent v0.5 (basic Q&A, SQL tool only)
├─ Vector store setup (Pinecone) with initial document index
├─ RLS enforcement (Redshift + Aurora)
├─ Agent chat interface (React web app)
└─ Audit logging (CloudWatch + Aurora audit_logs table)

PHASE 3 (Days 61–90): Value-Creation & Operationalization
Deliverables:
├─ Scenario Agent v0.5 (LBO model integration)
├─ Value-Creation Agent v0 (playbook recommendations)
├─ Observability (CloudWatch dashboards, X-Ray traces)
├─ SLO/SLI tracking (uptime, latency, accuracy)
├─ Runbooks (incident response, data troubleshooting)
├─ Security audit (IAM review, RLS validation, penetration test)
└─ Go-live readiness checklist

SUCCESS METRICS (End of MVP):
├─ Time-to-Insight: 50%+ reduction (target: 4 weeks → 3 days)
├─ Analyst Adoption: 70%+ of diligence cycles use platform
├─ Data Freshness: 95%+ of tables <4 hours old
├─ Query Accuracy: >90% of agent responses correct (analyst feedback)
├─ Uptime: 99% (7 days × 24 hours, 1 incident/month acceptable)
└─ Cost: <$25K/month for 5 companies
```

### 13.2 Production Hardening (Months 4–6)

```
PRODUCTION PHASE (Months 4–6): Stabilize & Scale

Workstreams:

1. RELIABILITY & RESILIENCE
   ├─ Multi-AZ deployment for all stateful components
   ├─ Automated failover testing (monthly DR drills)
   ├─ Error budget monitoring (keep 99.5% SLA)
   ├─ Incident runbooks (20+ scenarios, tested monthly)
   └─ Deployment automation (canary + blue-green)

2. SECURITY & COMPLIANCE
   ├─ SOC 2 Type II audit (6-month evidence collection)
   ├─ Penetration testing (external firm)
   ├─ Secrets rotation automation (quarterly key rotation)
   ├─ GDPR / CCPA compliance (if EU/CA customers)
   ├─ Audit trail immutability (hash chain for audit logs)
   └─ Security patch management (monthly OS patching)

3. PERFORMANCE & COST OPTIMIZATION
   ├─ Reserved capacity implementation (save 30–40%)
   ├─ Lambda memory optimization (right-sizing)
   ├─ Query optimization (materialized views, caching)
   ├─ Redshift cluster sizing (scale up/down as needed)
   └─ Cost allocation (chargeback per tenant)

4. AGENT MATURITY
   ├─ Scenario Agent v1.0 (full LBO model + sensitivity analysis)
   ├─ Value-Creation Agent v1.0 (playbook scoring + implementation roadmap)
   ├─ Evaluation framework (automated accuracy testing)
   ├─ Feedback loop (analyst feedback → model retraining)
   └─ Documentation (prompts, tools, evaluation criteria)

5. ONBOARDING AUTOMATION
   ├─ Runbook template (step-by-step guide for new company)
   ├─ Terraform/CDK templates (IaC for tenant provisioning)
   ├─ Automated CoA mapping (rules engine + ML classifier)
   ├─ Data quality checklist (automated validation)
   └─ Time-to-ready: 1–2 weeks (down from 4 weeks in MVP)

PRODUCTION METRICS:
├─ Uptime: 99.5% (SLA negotiated)
├─ Agent Accuracy: >95% (corrected responses post-feedback)
├─ Query Latency p95: <15 seconds
├─ Data Freshness: 100% of tables <4 hours old
├─ Cost per company: $4K–6K/month
└─ New company onboarding time: <2 weeks
```

---

## APPENDIX: Architecture Diagram Specifications

### For PowerPoint / Draw.io

```
HIGH-LEVEL ARCHITECTURE (Slide 1: "System Overview")
─────────────────────────────────────────────────────

[Analysts/Users]
      ↓ HTTPS
[API Gateway]
      ↓
[Agent Orchestrator (Bedrock Agent Core)]
      ├─→ [Diligence Agent]
      ├─→ [Scenario Agent]
      └─→ [Value-Creation Agent]
      ↓
[Tool Executor (Lambda)]
      ├─→ [SQL Tool] → [Redshift] ← [S3 Curated]
      ├─→ [Vector Search Tool] → [Pinecone] ← [S3 Raw + Chunks]
      └─→ [Scenario Calculator Tool] → [LBO Model Logic]
      ↓
[Audit Logger] → [RDS Aurora] + [CloudWatch]

───────────────────────────────────────────────────────────

DETAILED ARCHITECTURE (Slide 2: "Data Flows & Tenant Isolation")

[EXTERNAL SOURCES]
   ├─ Company A (NetSuite)
   ├─ Company B (SAP)
   └─ Company C (CSV exports)
      ↓ (via Glue Connectors + Lambda)
[AWS Glue] → [Lambda ETL Trigger]
      ↓
[S3 Landing Zone]
      ├─ s3://data-lake/landing/company_a/...
      ├─ s3://data-lake/landing/company_b/...
      └─ s3://data-lake/landing/company_c/...
      ↓ (EventBridge triggers transform)
[Spark Transform (Glue / Lambda)]
      ↓
[S3 Raw Zone] (deduplicated)
      ├─ s3://data-lake/raw/company_a/...
      ├─ s3://data-lake/raw/company_b/...
      └─ s3://data-lake/raw/company_c/...
      ↓ (Daily batch, EventBridge trigger)
[RDS Aurora] (metadata) + [Redshift Ingest] (analytics)
      ↓
[Redshift Curated Schema per Company]
      ├─ Schema: company_a_curated (fact_financials, dim_tables)
      ├─ Schema: company_b_curated
      └─ Schema: company_c_curated
      ↓ (Materialized views)
[Metric Cache (DynamoDB)]
[Semantic Layer (Data Catalog)]
      ↓
[Agent SQL Tool] → Query with RLS enforced
      ↓ (tenant_id filter auto-appended)
[Analyst Response (filtered by company)]

─────────────────────────────────────────────────────────────

SECURITY ISOLATION (Slide 3: "Tenant Isolation & Access Control")

[Analyst Login]
      ↓ (Cognito SSO)
[Cognito User Pool]
      ├─ User Group: PE_Analysts_CompanyA
      └─ Generate JWT token with tenant_id = 'company_a'
      ↓
[API Gateway] (validates JWT)
      ↓
[Lambda Tool Executor] (assume IAM role: company_a_analytics_role)
      ├─ Can access: S3://data-lake/company_a/*
      ├─ Can access: Redshift schema company_a_curated
      ├─ Can access: RDS tenant_a_audit table
      └─ Cannot access: Company B or C data (IAM policy denies)
      ↓
[Redshift Query] (RLS enforced)
      └─ WHERE company_id = 'company_a' (auto-appended)
      └─ Result: Only company_a rows returned
      ↓
[Analyst sees isolated results]
```

---

**End of Document**

This comprehensive architecture document covers all layers from ingestion through presentation, security considerations, observability, multi-tenancy, scaling strategies, and operational procedures.

**For your interview presentation:**
1. Print this document and use it as your speaker notes
2. Extract high-level points from each section for slide content
3. Build 2–3 architecture diagrams (high-level, detailed, security focus) using AWS/Evergreen icons
4. Be ready to dive deep on any section (agent orchestration, security model, data flows, cost optimization)
5. Tailor depth based on interviewer questions (focus more on architecture if architect-focused, more on agents if ML-focused, more on security if compliance-focused)

Good luck with your interview!
