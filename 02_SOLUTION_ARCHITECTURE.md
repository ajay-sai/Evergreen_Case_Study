# Solution Architecture & Technical Deep-Dive
## Data Unification & AI for Private Equity Finance & M&A

---

## Architecture Overview

### High-Level System Design

```
┌─────────────────────────────────────────────────────────────────────┐
│                    PORTFOLIO COMPANIES (3-5)                        │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐                │
│  │ Company A    │ │ Company B    │ │ Company C    │                │
│  │ ERP: SAP     │ │ ERP: NetSuite│ │ ERP: Oracle  │                │
│  │ Acct: Netsuite│ │ Acct: Custom │ │ Acct: Anaplan│               │
│  │ Files: Excel │ │ Files: Excel │ │ Files: Excel │                │
│  └──────────────┘ └──────────────┘ └──────────────┘                │
└──────────────────────────────────────────────────────────────────────┘
                                 │
                    ┌────────────▼────────────┐
                    │  DATA INGESTION LAYER   │
                    │  (Lambda + EventBridge) │
                    │  • ERP API Connectors   │
                    │  • File Parsers (CSV)   │
                    │  • Scheduled + Real-time│
                    └────────────┬────────────┘
                                 │
        ┌────────────────────────┼────────────────────────┐
        │                        │                        │
        ▼                        ▼                        ▼
    ┌────────────┐        ┌─────────────┐         ┌──────────┐
    │  S3 Data   │        │  RDS/Aurora │         │ Redshift │
    │  Lake      │        │ PostgreSQL  │         │Warehouse │
    │ (Raw)      │        │ (Transact)  │         │(Analytics│
    └────────────┘        └──────┬──────┘         └─────┬────┘
        │                        │                      │
        │                        │    RLS Enabled       │
        └────────────────────────┼──────────────────────┘
                                 │
        ┌────────────────────────▼────────────────────────┐
        │      UNIFIED DATA FABRIC & KNOWLEDGE LAYER      │
        │                                                 │
        │  ┌─────────────────────────────────────────┐   │
        │  │  Vector Store (Pinecone/Milvus)        │   │
        │  │  • Financial doc embeddings            │   │
        │  │  • RAG knowledge base                  │   │
        │  │  • Multi-tenant isolated indexes       │   │
        │  └─────────────────────────────────────────┘   │
        │                                                 │
        │  ┌─────────────────────────────────────────┐   │
        │  │  Canonical Data Schema                 │   │
        │  │  • Core Financial Metrics              │   │
        │  │  • Operational KPIs                    │   │
        │  │  • Metadata & Lineage                  │   │
        │  └─────────────────────────────────────────┘   │
        └────────────────────┬─────────────────────────┘
                             │
        ┌────────────────────▼────────────────────┐
        │   AMAZON BEDROCK AGENTCORE              │
        │   (Multi-Tenant, Multi-Agent)           │
        │                                         │
        │  ┌──────────────────────────────────┐  │
        │  │ Supervisor/Orchestrator Agent    │  │
        │  │ (Routes queries to specialists)  │  │
        │  └──────────────────────────────────┘  │
        │              │                          │
        │  ┌───────────┼───────────┬──────────┐  │
        │  │           │           │          │  │
        │  ▼           ▼           ▼          ▼  │
        │ ┌──────┐ ┌──────────┐ ┌───────┐ ┌──┐ │
        │ │ DD   │ │Scenario  │ │VC     │ │.. │
        │ │Agent │ │Agent     │ │Agent  │ └──┘ │
        │ └──┬───┘ └────┬─────┘ └───┬───┘      │
        │    │         │           │          │
        │    └─────────┼───────────┘          │
        │              │                       │
        │  ┌───────────▼──────────────────┐   │
        │  │ Agent Tools (Lambda)         │   │
        │  │ • Query Redshift             │   │
        │  │ • RAG retrieval              │   │
        │  │ • Cross-company comparison   │   │
        │  │ • Report generation          │   │
        │  └───────────┬──────────────────┘   │
        │              │                       │
        └──────────────┼───────────────────────┘
                       │
        ┌──────────────▼────────────────┐
        │   ANALYST INTERFACE           │
        │ ┌─────────────────────────┐   │
        │ │ REST API / Web Portal   │   │
        │ │ • Real-time agents      │   │
        │ │ • Report output         │   │
        │ │ • Analyst approval WF   │   │
        │ │ • Audit trail viewer    │   │
        │ └─────────────────────────┘   │
        │ ┌─────────────────────────┐   │
        │ │ IAM + Cognito           │   │
        │ │ • RBAC by portfolio     │   │
        │ │ • Row-level access      │   │
        │ └─────────────────────────┘   │
        └───────────────────────────────┘
```

---

## Component Details & AWS Service Specification

### 1. DATA INGESTION LAYER

#### Service: AWS Lambda + EventBridge + AWS Glue

**Purpose:** Automated, repeatable data extraction from portfolio companies into unified schema

**Components:**

```
A. ERP API Connectors (Lambda Functions)
   ├── SAP Connector
   │   └── Extract P&L, Balance Sheet, Trial Balance
   │   └── Frequency: Daily batch + real-time GL entries
   │   └── Output: Standardized GL format to S3
   │
   ├── NetSuite Connector
   │   └── Extract GL, P&L, Cash, AR/AP aging
   │   └── Frequency: Daily (native NetSuite API support)
   │   └── Output: CSV → S3
   │
   └── Oracle/Dynamics Connectors (Custom or partner pre-built)
       └── Extract core financial master data
       └── Frequency: Daily batch
       └── Output: CSV → S3

B. File Parsers (Lambda)
   ├── Excel (.xlsx)
   │   └── Operational metrics (customer count, headcount, etc.)
   │   └── Trigger: Upload to designated S3 bucket
   │   └── Output: JSON → S3
   │
   ├── PDF Extractor (DocParse / Textract)
   │   └── Financial statements, board reports, audit findings
   │   └── Output: Structured text + embeddings → S3 + Vector DB
   │
   └── CSV Parsers
       └── Market data, external benchmarks
       └── Output: JSON → S3

C. Event Orchestration (EventBridge)
   ├── Scheduled triggers: Daily 2 AM extraction
   ├── Manual triggers: On-demand via API
   ├── Fan-out: Trigger transformation pipeline post-ingestion
   └── Dead-letter queue for failed extractions

D. Data Cataloging (AWS Glue Data Catalog)
   ├── Auto-discovered schema from ingested data
   ├── Metadata tracking: source system, last updated, owner
   ├── Column-level lineage for audit trail
   └── Tag by portfolio company (multi-tenant awareness)
```

**Security Model:**
```
AWS Secrets Manager:
├── ERP API credentials (encrypted, rotated quarterly)
├── Database credentials (separate per portfolio company)
└── API keys for external data providers

Network:
├── VPC endpoints to source systems (private connectivity)
├── IAM roles: Lambda assumes role scoped to 1 portfolio company
├── Encryption: Data in transit (TLS 1.2+), at rest (AES-256)
```

---

### 2. DATA LAKE & WAREHOUSE LAYER

#### Service: Amazon S3 (Data Lake) + Amazon Redshift (Data Warehouse) + RDS Aurora PostgreSQL (Transactional)

**Data Architecture:**

```
S3 Data Lake Structure:
/data-lake/
├── /raw/                          (Ingested, no transformation)
│   ├── /portfolio-company-a/
│   │   ├── /gl/2024-01-15.json
│   │   ├── /ar-aging/2024-01-15.csv
│   │   └── /documents/invoice_sample.pdf
│   └── /portfolio-company-b/
│       └── ... (similar structure, partition by date)
│
├── /processed/                    (Cleaned, deduplicated)
│   ├── /gl-standardized/
│   │   ├── portfolio_company_id=A/2024-01-15.parquet
│   │   └── portfolio_company_id=B/2024-01-15.parquet
│   └── /operational-metrics/
│       ├── portfolio_company_id=A/2024-01-15.parquet
│       └── portfolio_company_id=B/2024-01-15.parquet
│
└── /curated/                      (Analytics-ready, aligned to schema)
    ├── /financial-metrics/
    │   └── facts_monthly_metrics.parquet
    ├── /operational-metrics/
    │   └── facts_operational_kpis.parquet
    └── /documents/
        └── embeddings_financial_docs.parquet (vector embeddings)

Lifecycle Policies:
├── Raw: 30-day retention
├── Processed: 1-year retention
├── Curated: Indefinite (for time-series analysis)
├── Archive to Glacier: Data >2 years
```

**Canonical Data Schema:**

```yaml
Core Financial Metrics (Monthly):
  portfolio_company_id: UUID
  fiscal_year: INT
  fiscal_month: INT
  revenue: DECIMAL(15,2)
  cost_of_goods_sold: DECIMAL(15,2)
  gross_profit: DECIMAL(15,2)
  gross_margin_pct: DECIMAL(5,2)
  operating_expenses: DECIMAL(15,2)
  ebitda: DECIMAL(15,2)
  ebitda_margin_pct: DECIMAL(5,2)
  net_income: DECIMAL(15,2)
  free_cash_flow: DECIMAL(15,2)
  normalized_working_capital: DECIMAL(15,2)
  data_source_system: VARCHAR (SAP, NetSuite, Oracle, etc.)
  last_update_timestamp: TIMESTAMP
  data_quality_score: DECIMAL(3,2)  # 0-1, flags low quality
  audit_trail_id: UUID

Operational Metrics (Monthly):
  portfolio_company_id: UUID
  fiscal_year: INT
  fiscal_month: INT
  headcount_total: INT
  headcount_sales: INT
  headcount_ops: INT
  customer_count: INT
  revenue_per_employee: DECIMAL(12,2)
  customer_acquisition_cost: DECIMAL(10,2)
  customer_lifetime_value: DECIMAL(12,2)
  churn_rate_pct: DECIMAL(5,2)
  avg_deal_size: DECIMAL(12,2)
  sales_cycle_days: INT
  product_mix_by_category: JSON  # {category: pct}
  data_source_system: VARCHAR
  last_update_timestamp: TIMESTAMP
```

**Amazon Redshift Configuration:**

```
Redshift Cluster (Managed):
├── Cluster: dc2.large (2-4 nodes for MVP, auto-scaling post-MVP)
├── Database: pe_analytics_db
│
├── Schema: finance
│   ├── facts_monthly_metrics (partitioned by portfolio_company_id, fiscal_year)
│   ├── facts_operational_kpis
│   ├── dim_company (portfolio company master data)
│   ├── dim_date
│   └── dim_metrics_reference
│
├── Schema: raw (staging)
│   ├── stg_gl_entries (before aggregation)
│   └── stg_operational_raw
│
├── Row-Level Security (RLS) Policies:
│   ├── Rule 1: IF user_role = 'analyst_company_a' THEN filter (portfolio_company_id = 'company_a')
│   ├── Rule 2: IF user_role = 'cfo_portfolio' THEN allow all companies
│   └── Rule 3: IF user_role = 'external_auditor' THEN filter (data NOT confidential)
│
├── Materialized Views:
│   ├── v_company_benchmark (aggregated peer metrics for comparison)
│   ├── v_trailing_twelve_months (TTM calculations)
│   └── v_year_over_year_analysis (YoY growth rates)
│
└── Data Refresh Schedule:
    ├── Incremental daily (previous 3 days reprocessed for catch-ups)
    ├── Full refresh monthly (reconciliation)
    └── Query performance optimized via dist keys + sort keys
```

**RDS Aurora PostgreSQL Configuration:**

```
Aurora Cluster:
├── Cluster: db.r6g.large (primary + standby for HA)
├── Purpose: Transactional data + tenant isolation metadata
├── Auto-scaling read replicas (up to 3) for agent query load
│
├── Schema: app
│   ├── tenants (portfolio companies)
│   │   ├── tenant_id: UUID
│   │   ├── company_name: VARCHAR
│   │   ├── data_isolation_level: ENUM (strict, moderate, shared)
│   │   └── enabled_agents: JSON (which agents have access)
│   │
│   ├── users
│   │   ├── user_id: UUID
│   │   ├── email: VARCHAR
│   │   ├── tenant_id: UUID (FK)
│   │   ├── role: ENUM (analyst, manager, cfo, auditor)
│   │   └── permissions: JSON (fine-grained)
│   │
│   ├── agent_executions (audit log)
│   │   ├── execution_id: UUID
│   │   ├── agent_type: ENUM (diligence, scenario, vc)
│   │   ├── tenant_id: UUID (FK, for isolation)
│   │   ├── user_id: UUID (FK)
│   │   ├── query: TEXT (what analyst asked)
│   │   ├── result_summary: JSONB
│   │   ├── source_queries: JSON (which DB queries executed)
│   │   ├── confidence_score: DECIMAL(3,2)
│   │   ├── analyst_approved: BOOLEAN
│   │   ├── execution_timestamp: TIMESTAMP
│   │   ├── input_data_version: VARCHAR
│   │   └── row_level_security_context: JSON
│   │
│   └── document_index (for RAG)
│       ├── doc_id: UUID
│       ├── tenant_id: UUID (FK)
│       ├── document_type: ENUM (financial_stmt, board_paper, audit_findings)
│       ├── source_system: VARCHAR
│       ├── extraction_date: TIMESTAMP
│       ├── text_content: TEXT
│       ├── embedding_vector_id: UUID (FK to Pinecone)
│       └── last_accessed: TIMESTAMP
│
├── Row-Level Security (RLS):
│   └── Policy: CREATE POLICY tenant_isolation ON agent_executions
│       USING (tenant_id = current_setting('app.current_tenant')::UUID)
│
└── Connection Pooling:
    ├── PgBouncer (300 pooled connections)
    ├── TTL: 600 seconds
    └── Prevents connection exhaustion from agent parallel queries
```

---

### 3. KNOWLEDGE & AI LAYER

#### Service: Vector Database (Pinecone / Milvus) + Bedrock Knowledge Bases

**Vector Store Architecture (Pinecone):**

```
Pinecone Namespace Structure:
├── /portfolio-company-a/
│   ├── /financial-docs/
│   │   ├── embeddings from P&L statements
│   │   ├── embeddings from cash flow statements
│   │   ├── embeddings from audit findings
│   │   ├── embeddings from board papers
│   │   ├── Metadata: {"doc_id", "doc_type", "fiscal_period", "confidence"}
│   │   └── Isolation: Only searchable if user has access to Company A
│   │
│   ├── /operational-context/
│   │   ├── embeddings from org charts
│   │   ├── embeddings from process documentation
│   │   └── Metadata: {"doc_id", "entity_type"}
│   │
│   └── /external-context/
│       ├── embeddings from comparable company analysis
│       ├── embeddings from industry benchmarks
│       └── Metadata: {"source", "publication_date"}
│
├── /portfolio-company-b/
│   └── (identical structure)
│
├── /shared-context/
│   ├── PE industry standards (white papers, best practices)
│   ├── Valuation methodologies (LBO playbook, etc.)
│   └── Accessible to all users (no tenant filtering)
│
└── Embedding Configuration:
    ├── Model: OpenAI text-embedding-3-large (1536 dims)
    ├── Rerank: Cohere reranker for top-K retrieval
    ├── Similarity threshold: 0.75 (only return relevant docs)
    └── Metadata filtering: Always filter by tenant_id
```

**Amazon Bedrock Knowledge Bases Configuration:**

```
Knowledge Base 1: Portfolio Company Financials
├── Data source: S3 /curated/financial-metrics/ (parquet + CSV)
├── Ingestion: Daily automated sync
├── Embedding model: Titan Embeddings
├── Vector store integration: Pinecone
├── Retrieval strategy: Hybrid (keyword + semantic)
├── Access control: Multi-tenant isolation via Cognito groups
└── Output format: Structured JSON (for agent consumption)

Knowledge Base 2: Financial Documents & Filings
├── Data source: S3 /processed/documents/
├── Ingestion: On-upload via Lambda trigger
├── Document types: P&L, Balance Sheet, Cash Flow, Board Minutes, Audit Reports
├── Metadata extraction: doc type, fiscal period, confidence
├── Chunking strategy: Smart chunking (paragraph-level for financial docs)
└── Sync frequency: Real-time

Retrieval Configuration:
├── Top-K: 5 most relevant documents per query
├── Similarity threshold: 0.70 (balance precision vs. recall)
├── Reranking: Enabled (improve relevance of top results)
├── Caching: Query results cached for 24 hours (cost optimization)
└── Filtering: Always include tenant_id in retrieval context
```

---

### 4. AI AGENT ORCHESTRATION LAYER

#### Service: Amazon Bedrock AgentCore (Multi-Agent Collaboration)

**Multi-Agent Architecture:**

```
┌─────────────────────────────────────────────────────┐
│         SUPERVISOR/ORCHESTRATOR AGENT               │
│  (Claude 3 Opus - 200K context, complex reasoning) │
│                                                     │
│  Role: Route queries → Specialize sub-agents       │
│  Input: Analyst natural language question          │
│  Output: Synthesized insights from sub-agents      │
│                                                     │
│  Prompt snippet:                                    │
│  "You are a PE finance expert. Given the analyst's │
│   question, determine which specialist agent to    │
│   invoke: Diligence (profiling), Scenario          │
│   (modeling), or Value Creation (cross-portfolio   │
│   benchmarking). Synthesize their outputs into a   │
│   cohesive recommendation."                         │
└──┬────────────────────────────────────────────────┬┘
   │                                                │
   ├─────────────────────────────────────────────┬┤
   │                                             │
   ▼                                             ▼
┌──────────────────────┐              ┌───────────────────────┐
│ DILIGENCE AGENT      │              │ SCENARIO AGENT        │
│ (Claude 3 Sonnet)    │              │ (Claude 3 Sonnet)     │
│                      │              │                       │
│ Specialization:      │              │ Specialization:       │
│ • Profiling (red     │              │ • "What if" modeling  │
│   flags, opportunities)│              │ • Sensitivity analysis│
│ • Benchmarking       │              │ • Scenario outputs    │
│ • Trend analysis     │              │ • Return projections  │
│                      │              │                       │
│ Tools:               │              │ Tools:                │
│ • QueryRedshift()    │              │ • QueryRedshift()     │
│ • RetrieveRAG()      │              │ • ModelScenario()     │
│ • GenerateReport()   │              │ • CalcReturns()       │
│                      │              │ • CompareToBaseline() │
└──────────────────────┘              └───────────────────────┘
          │                                    │
          └────────┬───────────────────────────┘
                   │
                   ▼
            ┌──────────────────┐
            │ VALUE CREATION   │
            │ AGENT (Future)   │
            │                  │
            │ Cross-portfolio  │
            │ benchmarking     │
            └──────────────────┘
```

**Sub-Agent Specifications:**

```
AGENT 1: DILIGENCE AGENT
├── Model: Claude 3 Sonnet (200K context, cost-optimized)
├── Training: Fine-tuned on PE due diligence playbooks
├── System prompt:
│   "You are a PE diligence expert. Analyze the provided
│    financial & operational metrics for a portfolio company.
│    Identify red flags (revenue decline, margin compression,
│    cash burn), opportunities (cost reduction, pricing upside),
│    and benchmark vs. portfolio peers."
│
├── Input schema:
│   {
│     "company_id": "uuid",
│     "query": "What is the health of Company A?",
│     "analysis_depth": "brief|detailed" (brief: <15min, detailed: <30min),
│     "include_benchmarking": true,
│     "fiscal_period": "2024-Q4"
│   }
│
├── Tools (Lambda action groups):
│   ├── tool_query_redshift()
│   │   └── Executes: SELECT * FROM facts_monthly_metrics WHERE company_id = ? LIMIT 24
│   │   └── Returns: Last 24 months of metrics
│   │
│   ├── tool_retrieve_rag(query="revenue trends")
│   │   └── Calls Pinecone: Retrieve financial docs matching query
│   │   └── Returns: Top 5 relevant doc excerpts + citations
│   │
│   ├── tool_compute_metrics()
│   │   └── Computes: YoY growth, margin trends, ratios
│   │   └── Returns: Derived metrics
│   │
│   ├── tool_benchmark_vs_peers()
│   │   └── Queries: Top/bottom performers in each metric
│   │   └── Returns: Percentile rankings, outliers
│   │
│   └── tool_generate_report()
│       └── Formats: Executive brief with reasoning
│       └── Returns: Markdown report
│
└── Output schema:
    {
      "executive_summary": "string (2-3 sentences)",
      "red_flags": [
        {
          "category": "string",
          "finding": "string",
          "severity": "critical|high|medium",
          "supporting_data": "string (cites source)"
        }
      ],
      "opportunities": [...similar structure...],
      "benchmarking": {
        "metric": "EBITDA margin",
        "company_value": 0.28,
        "peer_median": 0.32,
        "peer_75th_percentile": 0.35,
        "action": "Below median, investigate cost structure"
      },
      "confidence_score": 0.85,
      "analyst_sign_off_required": true,
      "audit_trail": {
        "executed_queries": [...],
        "retrieved_documents": [...],
        "reasoning_steps": [...]
      }
    }

AGENT 2: SCENARIO AGENT
├── Model: Claude 3 Sonnet
├── System prompt:
│   "You are a PE financial modeler. Given a portfolio
│    company's baseline financials and hypothetical
│    scenarios (e.g., COGS reduction, price increase,
│    synergy realization), model the impact on P&L,
│    cash flow, and returns (MOIC, IRR)."
│
├── Input schema:
│   {
│     "company_id": "uuid",
│     "baseline_year": 2024,
│     "projection_years": 5,
│     "scenarios": [
│       {
│         "scenario_name": "Cost Reduction",
│         "assumptions": {
│           "cogs_reduction_pct": 10,
│           "opex_reduction_pct": 5,
│           "implementation_months": 6
│         }
│       }
│     ],
│     "entry_multiple": 7.5,
│     "exit_multiple": 9.5,
│     "debt_principal": 100000000
│   }
│
├── Tools:
│   ├── tool_build_projection_model()
│   │   └── 5-year P&L/CF model from baseline
│   │
│   ├── tool_apply_scenario()
│   │   └── Apply scenario assumptions
│   │
│   ├── tool_calculate_returns()
│   │   └── Compute MOIC, IRR, CASH payback
│   │
│   └── tool_sensitivity_analysis()
│       └── Vary key drivers, show impact on IRR
│
└── Output schema:
    {
      "scenario_results": [
        {
          "scenario_name": "...",
          "baseline_revenue_2024": 500000000,
          "projected_revenue_2029": 650000000,
          "revenue_cagr": 0.05,
          "ebitda_2029": 195000000,
          "ebitda_margin_2029": 0.30,
          "fcf_cumulative_5yr": 320000000,
          "moic": 2.8,
          "irr": 0.28,
          "sensitivity": {
            "driver": "revenue_growth_rate",
            "range": [-2%, +2%],
            "irr_sensitivity": [0.22, 0.34]
          }
        }
      ],
      "audit_trail": {...}
    }

AGENT 3: VALUE CREATION AGENT (Stretch - Phase 2)
├── Model: Claude 3 Opus (better reasoning for cross-company analysis)
├── Purpose: Identify best practices & replicable playbooks across portfolio
├── Input: Query on improvement opportunity (e.g., "How can we improve customer acquisition efficiency?")
├── Tools:
│   ├── tool_benchmark_all_companies()
│   │   └── Rank all companies on metric, identify leaders
│   │
│   ├── tool_deep_dive_leader()
│   │   └── Retrieve docs/context from leading company
│   │
│   ├── tool_identify_playbook()
│   │   └── Synthesize what leaders do differently
│   │
│   └── tool_estimate_uplift()
│       └── Model impact if laggard adopts leader's practice
│
└── Output: Actionable playbook with projected impact
```

---

### 5. SECURITY & MULTI-TENANT ISOLATION

#### Identity & Access Management

```
AWS Cognito Configuration:
├── User Pools:
│   └── pe-analytics-users (Single identity pool for all users)
│
├── Tenant Groups (Cognito Groups):
│   ├── analysts_company_a (Analysts for Company A only)
│   ├── analysts_company_b
│   ├── managers_all (Portfolio managers see all companies)
│   ├── cfo_portfolio (CFO sees all companies)
│   └── external_auditors (Read-only, limited companies)
│
├── Custom Attributes:
│   ├── tenant_id (Portfolio company ID)
│   ├── access_level (read, read_write, admin)
│   ├── data_classification (public, internal, confidential)
│   └── approved_agents (comma-separated: diligence, scenario, vc)
│
└── MFA: Required for all users; FIDO2/WebAuthn recommended

AWS IAM Roles:
├── Role: analyst_company_a_role
│   ├── Assume trust policy: Allow Cognito identity provider
│   ├── Permissions:
│   │   ├── redshift:DescribeTableRestoreStatus
│   │   ├── redshift-data:ExecuteStatement (filtered to company_a schema)
│   │   ├── s3:GetObject (company_a prefix only)
│   │   ├── bedrock:InvokeAgent (company_a execution context)
│   │   └── secretsmanager:GetSecretValue (company_a credentials)
│   └── Restrictions:
│       ├── Deny: * (default deny all)
│       ├── Allow only listed actions above
│       └── SessionDuration: 8 hours
│
├── Role: cfo_portfolio_role
│   ├── Permissions: All companies + cross-company comparison
│   └── SessionDuration: 8 hours
│
└── Role: bedrock_agent_execution_role
    ├── Assumed by agents when executing tools
    ├── Permissions:
    │   ├── redshift-data:ExecuteStatement
    │   ├── s3:GetObject
    │   ├── bedrock:RetrieveAndGenerate
    │   └── lambda:InvokeFunction (for agent tools)
    └── Trust policy: Limited to Bedrock service principal
```

#### Multi-Tenant Data Isolation

```
Row-Level Security (PostgreSQL / Aurora):
├── Enable RLS on critical tables:
│   ├── agent_executions
│   ├── document_index
│   └── user_permissions
│
├── Policy 1: tenant_isolation
│   ├── CREATE POLICY tenant_isolation_policy
│   │   ON agent_executions
│   │   FOR SELECT
│   │   USING (tenant_id = current_setting('app.current_tenant')::UUID)
│   │
│   └── Enforcement:
│       ├── On session start, SET app.current_tenant = 'company_a_uuid'
│       ├── All SELECT queries automatically filtered
│       ├── Cannot be bypassed by role (enforced at DB layer)
│       └── Audit logging: All access logged to audit table
│
├── Policy 2: role_based_access
│   ├── Managers can see all tenants (policy allows)
│   ├── Analysts filtered to assigned tenants
│   └── Auditors filtered to non-confidential data only
│
└── Testing & Validation:
    ├── Quarterly penetration testing (cross-tenant data access)
    ├── Automated tests: Each role queries expected rows only
    └── Audit review: Monthly RLS policy compliance check

Redshift RLS (if using Redshift for multi-tenant):
├── Redshift lacks native RLS; implement via:
│   ├── Option A: Views + column-level permissions
│   │   ├── CREATE VIEW v_company_a_metrics AS
│   │   │   SELECT * FROM facts_monthly_metrics
│   │   │   WHERE portfolio_company_id = 'company_a'
│   │   ├── GRANT SELECT ON v_company_a_metrics TO analyst_company_a_role
│   │   └── Analysts query view, not base table
│   │
│   └── Option B: Data mart per tenant (separate Redshift schema)
│       ├── schema: company_a_analytics (data only for Company A)
│       ├── schema: company_b_analytics
│       ├── ETL process populates schemas from central source
│       └── Analysts granted access to their schema only

Vector Store Isolation (Pinecone):
├── Separate namespace per tenant
│   ├── /portfolio-company-a/
│   ├── /portfolio-company-b/
│   └── Metadata filtering: Always include tenant_id in queries
│
├── Bedrock Knowledge Base Configuration:
│   └── Data source: Associate KB with specific tenant
│   └── Query context: Always pass tenant_id to retrieval
│   └── Result filtering: Post-process results to remove cross-tenant data
│
└── Validation:
    ├── Test: Analyst from Company A queries Company B KB → No results
    ├── Test: Manager queries Company B KB → Full results
    └── Audit: Log all KB queries with user_id + tenant_id
```

#### Encryption & Secret Management

```
Encryption In Transit:
├── TLS 1.2 minimum (TLS 1.3 preferred)
├── All API calls over HTTPS
├── Lambda ↔ Redshift: VPC endpoints (no internet exposure)
├── Client ↔ API Gateway: TLS certificate (AWS Certificate Manager)
└── Bedrock → Lambda: Service-to-service encryption (IAM-based)

Encryption At Rest:
├── S3 Data Lake:
│   ├── Default: AES-256 (SSE-S3)
│   ├── Sensitive data: Customer-managed KMS key
│   └── Key rotation: Annual
│
├── Aurora PostgreSQL:
│   ├── DB encryption: AWS KMS (customer-managed key)
│   ├── Automated backups: Encrypted with same key
│   └── Key rotation: Annual
│
├── Redshift:
│   ├── Cluster encryption: AWS KMS
│   ├── Snapshots: Encrypted (inherit cluster key)
│   └── Spectrum (external tables in S3): Inherited S3 encryption
│
└── Vector Store (Pinecone):
    ├── Encryption: Pinecone managed (SOC 2 compliant)
    ├── At-rest encryption: AES-256
    └── Note: Pinecone does not support customer-managed keys (limitation)

Secrets Management (AWS Secrets Manager):
├── Credential Storage:
│   ├── ERP API keys (SAP, NetSuite, Oracle)
│   ├── Database credentials (Aurora, Redshift)
│   ├── Bedrock API access tokens
│   ├── Pinecone API key
│   └── External data provider credentials
│
├── Rotation Policy:
│   ├── Automatic rotation every 90 days
│   ├── Lambda trigger: Update credentials in-flight without downtime
│   ├── Audit: Rotation events logged to CloudTrail
│   └── Notification: Email on failed rotation attempts
│
├── Access Control:
│   ├── Only Lambda functions & agents can read secrets
│   ├── IAM policy: secretsmanager:GetSecretValue restricted to specific secrets
│   ├── Resource-based policy: No cross-account access
│   └── Audit logging: All secret read attempts logged
│
└── Compliance:
    ├── Secrets never logged or printed in error messages
    ├── Secrets not stored in environment variables
    └── Compliance check: Monthly rotation verification
```

---

### 6. OBSERVABILITY & AUDIT TRAIL

#### Logging & Monitoring

```
CloudWatch Logs:
├── Log Groups:
│   ├── /aws/lambda/bedrock-agents (Agent execution logs)
│   ├── /aws/lambda/data-ingestion (ETL logs)
│   ├── /aws/lambda/agent-tools (Tool execution logs)
│   ├── /aws/redshift/queries (Redshift query logs)
│   └── /aws/rds/postgres/audit (Aurora RLS audit logs)
│
├── Log Retention:
│   ├── Agent execution logs: 90 days (cost optimization)
│   ├── Audit/security logs: 2 years (compliance)
│   └── Query logs: 1 year
│
└── Log Insights Queries:
    ├── Find all agent executions for company_a: fields @timestamp, agent_type, user_id | filter tenant_id="company_a"
    ├── Find failed agent calls: fields @message | filter @message like /ERROR/
    ├── Performance: fields @duration | stats avg(@duration) by agent_type

CloudWatch Metrics:
├── Agent-level metrics:
│   ├── Agent invocations (count)
│   ├── Agent latency (avg, p95, p99)
│   ├── Tool execution time (by tool)
│   ├── Error rate (by tool)
│   └── Model token usage (cost tracking)
│
├── Data layer metrics:
│   ├── Redshift query latency
│   ├── RDS connection pool utilization
│   ├── S3 request latency
│   └── Lambda concurrent executions
│
└── Business metrics:
    ├── Due diligence agents invoked per day
    ├── Avg time-to-insight (from query to report)
    ├── Analyst approval rate (how many outputs accepted)
    └── Cost per analysis (aggregate agent + compute costs)

X-Ray Tracing:
├── Enable tracing on Lambda functions (bedrock agents, tools)
├── Trace map: Request flows from API → Agent → Tools → Redshift
├── Error tracing: Identify bottlenecks & failures
└── Sampling rate: 10% for cost optimization, 100% for prod issues

Dashboard (CloudWatch):
├── Real-time agent activity
├── System health (latency, error rates)
├── Cost tracking (tokens, compute, storage)
└── Tenant-level metrics (queries per tenant, data freshness)
```

#### Audit Trail & Compliance

```
Audit Trail Design (PostgreSQL):
├── Table: audit_log
│   ├── audit_id: UUID (primary key)
│   ├── event_timestamp: TIMESTAMP
│   ├── event_type: ENUM (agent_invoked, tool_executed, data_accessed, approval_granted)
│   ├── actor: VARCHAR (user_id or service principal)
│   ├── actor_ip: INET
│   ├── tenant_id: UUID (always captured)
│   ├── resource: VARCHAR (which query, which company's data)
│   ├── action: VARCHAR (read, write, delete)
│   ├── result: ENUM (success, failure)
│   ├── error_message: TEXT (if failed)
│   ├── details: JSONB (full context)
│   │   ├── agent_execution_id
│   │   ├── tools_invoked: [...]
│   │   ├── source_queries_executed: [...]
│   │   ├── output_summary
│   │   └── analyst_approval_status
│   ├── retention_until: DATE (based on compliance policy)
│   └── immutable: BOOLEAN (cannot be updated, only inserted)
│
├── Triggers:
│   ├── ON agent execution → audit log entry
│   ├── ON data approval by analyst → audit log entry
│   ├── ON role/permission change → audit log entry
│   └── ON RLS policy violation attempt → audit log entry (security incident)
│
├── Immutability:
│   ├── No UPDATE or DELETE permissions on audit_log table
│   ├── Append-only: Only INSERT operations allowed
│   ├── Quarterly archival to immutable S3 (S3 Object Lock)
│   └── Compliance: Meet SOC 2 / ISO 27001 requirements

AWS CloudTrail:
├── Enabled for all AWS API calls (Lambda, Redshift, S3, etc.)
├── Log retention: 2 years in S3 + Athena for querying
├── Events:
│   ├── IAM role assumptions
│   ├── Secrets Manager access
│   ├── Data catalog metadata changes
│   └── Key management operations
│
└── Integration: Feed CloudTrail logs to SIEM (e.g., Splunk, ELK)

Compliance Reports:
├── Monthly: Data access audit (who accessed what, when)
├── Quarterly: RLS policy compliance verification
├── Annually: SOC 2 Type II audit readiness
└── Ad-hoc: Incident response (e.g., cross-tenant data leak investigation)
```

---

## Data Flow Diagrams

### Flow 1: Due Diligence Agent Execution

```
┌─────────────┐
│ Analyst:    │
│ "What are   │
│  red flags  │
│  for Co. A?"│
└──────┬──────┘
       │
       ▼
┌─────────────────────────────────────┐
│ API Gateway (REST endpoint)         │
│ POST /api/query                     │
│ Headers: AuthToken (Cognito JWT)    │
└──────┬──────────────────────────────┘
       │
       ▼
┌─────────────────────────────────────┐
│ Lambda: API Handler                 │
│ 1. Validate JWT token → Extract     │
│    user_id, tenant_id from token    │
│ 2. Set app.current_tenant =         │
│    tenant_id (for RLS)              │
│ 3. Parse query                      │
│ 4. Route to Bedrock Agent           │
└──────┬──────────────────────────────┘
       │
       ▼
┌─────────────────────────────────────┐
│ Amazon Bedrock AgentCore            │
│ Diligence Agent (Claude 3 Sonnet)   │
│                                     │
│ Analysis plan:                      │
│ 1. Call tool_query_redshift()       │
│ 2. Call tool_retrieve_rag()         │
│ 3. Call tool_benchmark_vs_peers()   │
│ 4. Call tool_compute_metrics()      │
│ 5. Call tool_generate_report()      │
└──────┬──────────────────────────────┘
       │
       ├─────────────────┬─────────────────┬──────────────────┐
       │                 │                 │                  │
       ▼                 ▼                 ▼                  ▼
   [Lambda]          [Lambda]         [Lambda]           [Lambda]
 query_redshift    retrieve_rag  benchmark_peers    generate_report
       │                 │                 │                  │
       ▼                 ▼                 ▼                  ▼
   ┌────────────┐  ┌───────────┐  ┌──────────────┐  ┌────────────┐
   │Redshift    │  │ Pinecone  │  │ Redshift     │  │ S3         │
   │Facts table │  │ KB Query  │  │ Aggregates   │  │ Report     │
   │(RLS scoped)│  │           │  │              │  │ Storage    │
   └────────────┘  └───────────┘  └──────────────┘  └────────────┘
       │                 │                 │                  │
       └─────────────────┴─────────────────┴──────────────────┘
                         │
                         ▼
              ┌────────────────────┐
              │ Agent Synthesis:   │
              │ Combine results →  │
              │ Red flags list     │
              │ + Opportunities    │
              │ + Benchmarking     │
              └────────┬───────────┘
                       │
                       ▼
        ┌──────────────────────────────┐
        │ Lambda: Audit Logger         │
        │ INSERT into audit_log:       │
        │ - agent_execution_id         │
        │ - tenant_id (Co. A)          │
        │ - user_id                    │
        │ - output_summary             │
        │ - approval_status: PENDING   │
        └──────────┬───────────────────┘
                   │
                   ▼
        ┌──────────────────────────────┐
        │ Return to Analyst:           │
        │ Executive Brief (JSON/HTML)  │
        │ - Red flags with sources     │
        │ - Opportunities              │
        │ - Confidence score           │
        │ [APPROVE] [REQUEST REVISIONS]│
        └──────────────────────────────┘
```

---

## Technology Stack Summary

| Layer | Service | Purpose |
|-------|---------|---------|
| **Ingestion** | Lambda + EventBridge | Event-driven ETL |
| | AWS Glue | Schema discovery & cataloging |
| **Storage** | S3 | Data lake (raw → curated) |
| | RDS Aurora PostgreSQL | Transactional + audit logs |
| | Amazon Redshift | Analytics warehouse (RLS) |
| **Knowledge** | Pinecone / Milvus | Vector embeddings + RAG |
| | Bedrock Knowledge Bases | Document indexing & retrieval |
| **AI/Agents** | Amazon Bedrock AgentCore | Multi-agent orchestration |
| | Claude 3 (Sonnet, Opus) | LLM models for agents |
| | Bedrock Guardrails | Output filtering + compliance |
| **Compute** | Lambda | Serverless agent tools |
| **API** | API Gateway | REST endpoint for analysts |
| **Identity** | Cognito | User authentication & groups |
| **Security** | IAM | Fine-grained access control |
| | VPC Endpoints | Private connectivity |
| | Secrets Manager | Credential management |
| | KMS | Encryption key management |
| **Monitoring** | CloudWatch | Logs, metrics, dashboards |
| | X-Ray | Distributed tracing |
| | CloudTrail | API audit logging |

---

**Next Document:** 03_IMPLEMENTATION_ROADMAP.md

