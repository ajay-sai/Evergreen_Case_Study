# 90-Day Implementation Roadmap
## Data Unification & AI for Private Equity Finance & M&A

---

## Executive Summary: Phase-Based Delivery

**Program Timeline:** 90 days to MVP across 3-5 portfolio companies  
**Delivery Model:** Phased rollout with early wins + risk mitigation

| Phase | Timeline | Milestone | Deliverable | Teams |
|-------|----------|-----------|-------------|-------|
| **Phase 0: Readiness** | Days 1-10 | Data assessment complete | Data readiness report | Solutions Architect + IT |
| **Phase 1: Foundation** | Days 11-30 | Infrastructure ready | Cloud environment live, first ETL completed | Infra + Data Engineering |
| **Phase 2: MVP** | Days 31-60 | Due Diligence Agent ready | Agent producing analyst briefs for Company A | ML Engineering + Analytics |
| **Phase 3: Scale & Validate** | Days 61-90 | Repeatable pattern proven | Second company onboarded, agent improvements | Full team |

**Success Gate:** MVP acceptance by PE leadership → 50%+ time savings in due diligence prep

---

## PHASE 0: READINESS & PLANNING (Days 1-10)

### Objective
Validate data readiness, establish team structure, finalize requirements

### Week 1 Activities

**Day 1-2: Kickoff & Team Alignment**
```
✓ Kickoff meeting: Solutions Architect + Delivery Manager + PE IT lead
✓ Review case study requirements (business objectives, scope, constraints)
✓ Establish governance: Weekly standup, steering committee cadence
✓ Create project charter & communication plan
✓ Identify key stakeholders: CFO, Portfolio managers, IT security
```

**Day 3-5: Data Readiness Assessment**
```
Task: Assess data accessibility & quality across 3-5 portfolio companies

Activities:
└─ Company A (SAP ERP):
   ├─ Interview SAP admin → API capabilities for GL export?
   ├─ Document: GL structure, subsidiary hierarchy, chart of accounts
   ├─ Access: Can we connect to SAP's OData API?
   ├─ Timeline: How long to provision API access?
   ├─ Data quality: Sample data from last 24 months → Check for nulls, outliers
   ├─ Frequency: How often can we extract GL? (daily, hourly acceptable?)
   ├─ Metadata: Are metrics already calculated (EBITDA) or raw GL entries only?
   └─ Output: Readiness score (0-100: 0=blocked, 100=ready), blockers list

└─ Company B (NetSuite):
   ├─ NetSuite's native API excellent
   ├─ Customer-managed custom fields? → Document field mappings
   ├─ Open a technical account manager to ensure support
   └─ Expected readiness: 85%+

└─ Company C (Legacy system):
   ├─ Difficulty: Export data to Excel/CSV
   ├─ Manual first month? → OK for MVP
   ├─ Long-term: API roadmap or system replacement?
   └─ Workaround: Use RPA for automated Excel extraction (if needed)

Deliverable: Data Readiness Scorecard
├─ Per company: Data completeness, quality, access, latency
├─ Recommended load order: Start with highest readiness score
├─ Risk flags: Missing data, access delays, quality issues
└─ Mitigation plan for each blocker
```

**Day 6-7: Architecture Finalization & Tool Selection**
```
Decisions:
├─ Vector DB: Pinecone vs. Milvus vs. Weaviate
│  ├─ Recommendation: Pinecone (managed, easiest integration)
│  ├─ Alternative: Milvus (self-managed, lower cost, more control)
│  └─ Decision: Go with Pinecone for MVP (reduce operational burden)
│
├─ LLM Selection for Agents:
│  ├─ Claude 3 Sonnet: Cost-optimized, good reasoning
│  ├─ Claude 3 Opus: More expensive, best reasoning for complex queries
│  └─ Decision: Sonnet for Diligence/Scenario, Opus for Supervisor (if needed)
│
├─ Data Warehouse: Redshift vs. BigQuery vs. Snowflake
│  ├─ Constraint: AWS-centric architecture preferred
│  ├─ Decision: Redshift (native AWS, RLS, cost-effective)
│  └─ Redshift Spectrum: If querying external data later
│
├─ Authorization/Authentication:
│  ├─ Cognito vs. Okta vs. Azure AD
│  ├─ Constraint: PE firm may have existing IdP
│  ├─ Decision: AWS Cognito for MVP, integrate with PE's IdP later
│  └─ MFA: Required day 1
│
└─ API Gateway:
   ├─ Amazon API Gateway (native AWS)
   ├─ Throttling: 100 req/sec per tenant
   └─ Cache: 5-minute TTL on agent outputs
```

**Day 8-10: Planning & Documentation**
```
Deliverables:
├─ Technical Design Document (TDD): 20-30 pages
│  ├─ Architecture diagrams (data flow, agent orchestration)
│  ├─ Service specifications (each AWS service config)
│  ├─ Security model (RLS, IAM, encryption)
│  ├─ Data model (canonical schema with examples)
│  └─ Deployment checklist
│
├─ Project Plan:
│  ├─ Resource allocation: Engineers, data scientists, PMs
│  ├─ Dependencies & critical path
│  ├─ Risk register (top 10 risks)
│  └─ Weekly milestones
│
├─ Requirement Traceability Matrix:
│  ├─ Business requirements → Technical solution components
│  ├─ Traceability → Test cases
│  └─ Sign-off: PE leadership approval
│
└─ Communication Plan:
   ├─ Weekly stakeholder updates
   ├─ Steering committee (bi-weekly)
   └─ All-hands demos (post-phase completions)
```

### Phase 0 Exit Criteria
- [ ] Data readiness assessment completed for all 3-5 companies
- [ ] Technical design finalized & approved
- [ ] Infrastructure budget approved by PE CFO
- [ ] Team assigned & onboarded
- [ ] AWS project initiated, accounts provisioned

---

## PHASE 1: FOUNDATION & INFRASTRUCTURE (Days 11-30)

### Objective
Stand up cloud infrastructure, data pipelines, security foundation; complete first ETL run

### Week 2: Cloud Infrastructure & Data Foundation

**Days 11-14: AWS Environment Setup**
```
Tasks:
├─ AWS Account Setup:
│  ├─ Create AWS Organization for multi-tenant isolation
│  ├─ Provision account: pe-analytics-prod, pe-analytics-staging
│  ├─ Enable CloudTrail, Config, GuardDuty (security baseline)
│  ├─ VPC provisioning: 2 AZs, private subnets for RDS/Redshift
│  ├─ VPC Endpoints: S3, Secrets Manager, Bedrock (no internet exposure)
│  └─ Network ACLs: Restrict inbound to API Gateway + authorized sources
│
├─ Identity & Access (Day 11-12):
│  ├─ AWS IAM setup: Service roles for Lambda, Redshift, etc.
│  ├─ Cognito user pool: pe-analytics-users
│  ├─ Cognito groups: analysts_company_a, analysts_company_b, cfo_portfolio
│  ├─ Create test users (analysts, CFO) → Test login flow
│  └─ MFA enforcement: Require FIDO2 or virtual MFA
│
├─ Secrets Management (Day 12-13):
│  ├─ AWS Secrets Manager setup
│  ├─ Store secrets:
│  │  ├─ SAP API credentials
│  │  ├─ NetSuite API token
│  │  ├─ Redshift master password
│  │  ├─ Bedrock API access token
│  │  └─ Pinecone API key
│  ├─ Rotation policies: 90-day rotation for all secrets
│  └─ Test: Lambda can retrieve secret via IAM role
│
└─ Encryption & Compliance (Day 13-14):
   ├─ AWS KMS setup: Customer-managed keys for sensitive data
   ├─ Key policy: Only authorized services can decrypt
   ├─ Certificate Manager: HTTPS cert for API Gateway domain
   ├─ S3 bucket policy: Deny unencrypted PutObject operations
   └─ Test: Verify TLS handshake, encryption at rest
```

**Days 15-18: Data Layer Deployment**

```
Tasks:
├─ S3 Data Lake (Day 15):
│  ├─ Create bucket: pe-analytics-data-lake
│  ├─ Folder structure:
│  │  ├─ /raw/ (ingested, no transformation)
│  │  ├─ /processed/ (cleaned, standardized)
│  │  └─ /curated/ (analytics-ready)
│  ├─ Versioning: Enable (for audit trail)
│  ├─ Lifecycle policies:
│  │  ├─ Move to Glacier after 90 days
│  │  ├─ Archive to Deep Archive after 2 years
│  │  └─ Delete after 7 years (or per retention policy)
│  ├─ Block all public access
│  ├─ Encryption: Enable default AES-256 encryption
│  └─ Tagging: Name, Environment, CostCenter, DataClassification
│
├─ RDS Aurora PostgreSQL (Day 15-16):
│  ├─ Cluster: db.r6g.large (primary + standby)
│  ├─ Create database: pe_app_db
│  ├─ Create schemas:
│  │  ├─ app (application tables: tenants, users, agent_executions)
│  │  ├─ audit (audit_log immutable table)
│  │  └─ raw (staging for ETL)
│  ├─ RLS setup:
│  │  ├─ Enable RLS on critical tables
│  │  ├─ Create policies: tenant_isolation_policy
│  │  ├─ Test: Analyst from Co. A cannot see Co. B audit logs
│  │  └─ Monitoring: Log all RLS policy evaluations
│  ├─ Parameter groups:
│  │  ├─ log_statement = 'all' (for audit)
│  │  ├─ ssl = 1 (enforce TLS)
│  │  └─ max_connections = 500 (pooling)
│  ├─ Automated backups: Daily, 14-day retention
│  ├─ Multi-AZ: Enabled (automatic failover)
│  └─ Monitoring: Enhanced monitoring enabled
│
├─ Amazon Redshift (Day 16-17):
│  ├─ Cluster: dc2.large (2 nodes initial)
│  ├─ Database: pe_analytics
│  ├─ Create schemas:
│  │  ├─ finance (core fact/dimension tables)
│  │  ├─ raw (staging)
│  │  └─ reference (lookup tables)
│  ├─ Distribution strategy:
│  │  ├─ Dist key: portfolio_company_id (for performance)
│  │  ├─ Sort key: fiscal_date
│  │  └─ Rationale: Fast aggregation by company
│  ├─ Materialized views for common queries:
│  │  ├─ v_trailing_twelve_months
│  │  ├─ v_year_over_year_analysis
│  │  └─ v_company_benchmark
│  ├─ RLS equivalent (via views):
│  │  ├─ Create view: v_company_a_metrics (WHERE portfolio_company_id = 'A')
│  │  ├─ Grant analysts_company_a_role: SELECT on view only
│  │  └─ Analysts query view, not base table
│  ├─ Enhanced monitoring: Query queue, CPU, memory alerts
│  └─ Auto-scaling: Enable (scale up/down based on usage)
│
└─ Test (Day 18):
   ├─ Connectivity test: Lambda → Redshift via VPC endpoint (✓ works)
   ├─ Performance test: Query 100K rows, measure latency (target: <1 sec)
   ├─ Failover test: RDS failover, verify no data loss
   └─ Backup test: Restore snapshot to separate cluster (verify data integrity)
```

**Days 19-21: Vector Store & Knowledge Bases**

```
Tasks:
├─ Pinecone Setup (Day 19):
│  ├─ Create Pinecone project: pe-analytics
│  ├─ Create indexes:
│  │  ├─ Index: company-a-financial-docs (namespace: /portfolio-company-a/)
│  │  ├─ Index: company-b-financial-docs (namespace: /portfolio-company-b/)
│  │  └─ Index: shared-knowledge (namespace: /shared-context/, for industry knowledge)
│  ├─ Embedding model: OpenAI text-embedding-3-large (1536 dims)
│  ├─ Metadata filtering enabled (for tenant isolation)
│  ├─ Reranking: Enable Cohere reranker (improve relevance)
│  └─ Cost: ~$70-100/month for MVP volume (< 10M vectors)
│
├─ Sample Document Ingestion (Day 20):
│  ├─ Collect sample financial documents:
│  │  ├─ 3 months of P&L statements per company
│  │  ├─ Latest balance sheets
│  │  ├─ Board minutes (2 most recent)
│  │  └─ Latest audit report (1st 20 pages)
│  ├─ Parse PDFs → Extract text → Generate embeddings
│  ├─ Ingest into Pinecone with metadata:
│  │  ├─ doc_id, doc_type, fiscal_period, company_id
│  │  ├─ Verify metadata filtering works (isolate by tenant)
│  │  └─ Test: Query from Company A perspective → only Company A docs returned
│  ├─ Test retrieval (Day 20):
│  │  ├─ Query: "What was revenue in Q3?"
│  │  ├─ Expected: Retrieve Q3 financial statements
│  │  ├─ Score: Top-K results have high similarity (>0.8)
│  │  └─ Latency: <500ms for retrieval
│  │
│  └─ Document Versioning:
│      ├─ Update P&L statement (new data arrives)
│      ├─ Old version: kept for audit trail (can query historical)
│      └─ New version: tagged as "latest"
│
├─ Bedrock Knowledge Bases (Day 21):
│  ├─ Create Knowledge Base 1: Portfolio Financial Metrics
│  │  ├─ Data source: S3 /curated/financial-metrics/ (Parquet files)
│  │  ├─ Sync frequency: Daily (automatic)
│  │  ├─ Embedding: Use Bedrock's Titan Embeddings
│  │  ├─ Vector store: Pinecone (backend)
│  │  └─ Access control: Multi-tenant (filter by Cognito group)
│  │
│  ├─ Create Knowledge Base 2: Financial Documents
│  │  ├─ Data source: S3 /processed/documents/ (PDFs, Word, Excel)
│  │  ├─ Document parsing: Bedrock's document parsing capability
│  │  ├─ Chunking: Smart chunking for financial docs (section-level)
│  │  ├─ Sync frequency: Real-time (on upload)
│  │  └─ Retrieval strategy: Hybrid (keyword + semantic search)
│  │
│  └─ Test Knowledge Base retrieval:
│      ├─ Query: "What is the EBITDA for Company A?"
│      ├─ Expected: Retrieve relevant rows from financial metrics KB
│      ├─ Confidence: Bedrock returns confidence score + source citations
│      └─ Latency: <2 sec for retrieval
```

**Days 22-23: Lambda & API Gateway Setup**

```
Tasks:
├─ API Gateway (Day 22):
│  ├─ Create REST API: /api/analytics
│  ├─ Resource structure:
│  │  ├─ POST /query → Query agent endpoint
│  │  ├─ GET /agents → List available agents
│  │  ├─ GET /execution/{id} → Fetch agent execution result
│  │  ├─ POST /approval → Analyst approval workflow
│  │  └─ GET /audit-trail → Query audit logs
│  ├─ Authentication:
│  │  ├─ Authorizer: Cognito JWT validator
│  │  ├─ Authorization header: Bearer <jwt_token>
│  │  ├─ Scope: Validate token + extract tenant_id, user_id
│  │  └─ Deny: Invalid tokens, expired tokens, insufficient permissions
│  ├─ Throttling:
│  │  ├─ 100 requests/sec per API key (per analyst)
│  │  ├─ 10 requests/sec for real-time agent queries (expensive)
│  │  ├─ Burst: 200 req/sec (short spikes allowed)
│  │  └─ Monitoring: Alert if analyst exceeds quota
│  ├─ Caching:
│  │  ├─ 5-minute TTL on GET /agents (stable list)
│  │  ├─ No caching on POST /query (results change)
│  │  └─ Cost optimization: Reduce agent invocations from duplicate queries
│  ├─ Logging:
│  │  ├─ Log all requests (with sensitive data masking)
│  │  ├─ CloudWatch Logs: /aws/apigateway/pe-analytics
│  │  └─ Alert: Log any failed auth attempts (security)
│  └─ Domain setup:
│     ├─ Custom domain: api.pe-analytics.example.com
│     ├─ SSL certificate: AWS Certificate Manager (auto-renew)
│     └─ CORS: Enable for web portal (configure allowed origins)
│
└─ Lambda Infrastructure (Day 23):
   ├─ Lambda Layer: Shared dependencies
   │  ├─ Dependencies: boto3, pandas, requests, psycopg2, pinecone-client
   │  ├─ Size: Keep <50MB (uncompressed, ~10MB compressed)
   │  ├─ Version: Pin all package versions (no breaking changes)
   │  └─ Publish as layer: pe-analytics-dependencies-v1
   │
   ├─ Lambda Functions (base setup):
   │  ├─ Function: api-handler (handle incoming requests)
   │  │  ├─ Runtime: Python 3.11
   │  │  ├─ Memory: 512 MB (adequate for parsing + routing)
   │  │  ├─ Timeout: 30 sec (synchro call to agent)
   │  │  ├─ Reserved concurrency: 10 (prevent exhaustion)
   │  │  ├─ Environment vars:
   │  │  │  ├─ BEDROCK_REGION = us-east-1
   │  │  │  ├─ REDSHIFT_CLUSTER_ID = pe-analytics-prod
   │  │  │  └─ VECTOR_DB_ENDPOINT = pinecone-prod
   │  │  └─ IAM role: Assume cross-service role (scoped to tenant)
   │  │
   │  ├─ Function: bedrock-agent-executor (invoke Bedrock agents)
   │  ├─ Function: redshift-query-tool (Lambda tool for agent)
   │  ├─ Function: rag-retrieval-tool (Lambda tool for agent)
   │  ├─ Function: audit-logger (write to audit table)
   │  └─ Function: approval-workflow (analyst approval logic)
   │
   ├─ Monitoring Setup (Day 23):
   │  ├─ CloudWatch Insights dashboard:
   │  │  ├─ Lambda invocation count by function
   │  │  ├─ Error rates (track any issues)
   │  │  ├─ Duration: avg, p50, p95, p99 latencies
   │  │  └─ Cost estimate (token usage)
   │  ├─ Alarms:
   │  │  ├─ Error rate > 5% → Alert on-call engineer
   │  │  ├─ Duration p99 > 30 sec → Log for investigation
   │  │  └─ Concurrent executions > 80% reserved → Scale up concurrency
   │  └─ X-Ray tracing: Enable end-to-end tracing of requests
```

### Week 3: First ETL & Data Validation

**Days 24-26: ETL Pipeline (Company A)**

```
Tasks:
├─ Design ETL for Company A (SAP) (Day 24):
│  ├─ Data source: SAP GL module (via OData API)
│  ├─ ETL orchestration: AWS Glue + Lambda
│  ├─ Pipeline steps:
│  │  ├─ Step 1: Connect to SAP OData API
│  │  ├─ Step 2: Extract GL entries (all accounts, last 24 months)
│  │  ├─ Step 3: Standard transformations:
│  │  │  ├─ Data type conversions (amounts to DECIMAL)
│  │  │  ├─ Date parsing (fiscal calendar alignment)
│  │  │  ├─ Standardize account codes (map to canonical schema)
│  │  │  ├─ Currency conversion (if multi-currency)
│  │  │  └─ Aggregation: GL entries → Monthly metrics
│  │  ├─ Step 4: Load to S3 /raw/ bucket
│  │  ├─ Step 5: Load processed → S3 /processed/ bucket
│  │  ├─ Step 6: Load to Redshift facts table
│  │  └─ Step 7: Audit log insertion (source system, record count, hash)
│  │
│  ├─ Error handling:
│  │  ├─ API failure → Retry 3x with exponential backoff
│  │  ├─ Data validation fails → Write to dead-letter queue
│  │  ├─ Transformation error → Log error, fail safe (don't corrupt warehouse)
│  │  └─ Notification: Slack alert if pipeline fails
│  │
│  └─ Scheduling:
│     ├─ Daily trigger: 2 AM UTC (off-hours, low cost)
│     ├─ EventBridge rule: Trigger Lambda daily
│     └─ Manual trigger: API endpoint for on-demand runs
│
├─ Implement ETL (Day 25-26):
│  ├─ Python code:
│  │  ├─ Module: etl_company_a.py (300-400 lines)
│  │  ├─ Functions:
│  │  │  ├─ connect_to_sap_api()
│  │  │  ├─ extract_gl_entries(start_date, end_date)
│  │  │  ├─ transform_to_metrics(raw_data)
│  │  │  ├─ validate_data_quality(df)
│  │  │  ├─ write_to_s3(df, bucket, prefix)
│  │  │  └─ load_to_redshift(df, table_name)
│  │  └─ Error handling: Try-except, logging, rollback logic
│  │
│  ├─ Test ETL (Day 26):
│  │  ├─ Integration test: Extract sample data from SAP
│  │  ├─ Transformation test: Verify metrics calculation
│  │  ├─ Data quality check:
│  │  │  ├─ No NULLs in key fields (revenue, EBITDA)
│  │  │  ├─ Revenue > 0
│  │  │  ├─ EBITDA margin between -50% and +50% (sanity check)
│  │  │  ├─ YoY growth between -100% and +200% (outlier detection)
│  │  │  └─ Completeness: 100% of days covered
│  │  ├─ Redshift load test: 24 months of data loads successfully
│  │  ├─ Audit trail: Verify ETL logged in audit_log table
│  │  └─ Performance: ETL completes in <10 minutes (target)
│  │
│  └─ Production validation:
│     ├─ Compare ETL results vs. SAP reports (manual spot check)
│     ├─ Company A finance team validates 3-5 metrics
│     └─ Sign-off: Company A IT + Finance approve data
```

**Days 27-30: Data Quality & Documentation**

```
Tasks:
├─ Data Quality Framework (Day 27-28):
│  ├─ Test suite: pytest framework
│  ├─ Tests:
│  │  ├─ test_no_nulls_in_critical_fields()
│  │  ├─ test_revenue_positive()
│  │  ├─ test_ebitda_margin_within_range()
│  │  ├─ test_yoy_growth_outliers()
│  │  ├─ test_data_completeness(expected_row_count)
│  │  ├─ test_reconciliation_with_source(source_total, warehouse_total)
│  │  └─ test_rls_isolation(analyst_token, company_a) → should see Company A data only
│  │
│  ├─ Automated data quality:
│  │  ├─ Great Expectations framework (optional, nice-to-have)
│  │  ├─ Data profiling: Expect Labs, Dataedo
│  │  └─ Anomaly detection: Statistical thresholds + manual review
│  │
│  └─ Quality score:
│     ├─ Score = (valid_rows / total_rows) × 100
│     ├─ Target: >95% quality score
│     └─ Alert: <95% triggers investigation
│
├─ Infrastructure Documentation (Day 28-29):
│  ├─ Runbook: Step-by-step operational procedures
│  │  ├─ How to onboard a new portfolio company
│  │  ├─ How to debug ETL failures
│  │  ├─ How to rotate secrets
│  │  ├─ How to scale infrastructure (add Redshift nodes)
│  │  ├─ How to restore from backup
│  │  └─ Disaster recovery procedure (RTO/RPO targets)
│  │
│  ├─ Data dictionary:
│  │  ├─ Canonical schema documentation
│  │  ├─ Each field: Business definition, formula (if calculated), source system
│  │  └─ Example: "EBITDA = Revenue - COGS - OpEx - Depreciation (from GL account X)"
│  │
│  ├─ Architecture diagrams (visio/draw.io):
│  │  ├─ System architecture
│  │  ├─ Data flow
│  │  ├─ Network topology
│  │  └─ Security model
│  │
│  └─ Known issues & workarounds:
│     ├─ Issue 1: SAP API occasionally times out
│     ├─ Workaround: Implement circuit breaker pattern
│     └─ Issue 2: Currency conversion edge cases
│
└─ Phase 1 Exit Criteria (Day 30):
   ├─ [ ] All AWS infrastructure deployed & secured
   ├─ [ ] VPC, networking, identity configured
   ├─ [ ] S3, RDS, Redshift online & monitored
   ├─ [ ] Pinecone & Bedrock Knowledge Bases ready
   ├─ [ ] ETL for Company A successfully executed (first 3 months of data)
   ├─ [ ] Data quality validated (>95% score)
   ├─ [ ] Team trained on infrastructure & runbooks
   ├─ [ ] Disaster recovery tested (backup restore successful)
   └─ [ ] Documentation complete & reviewed
```

---

## PHASE 2: MVP AGENT DEVELOPMENT (Days 31-60)

### Objective
Build, train, and validate Diligence Agent; produce analyst-ready briefs

### Week 4-5: Diligence Agent Development

**Days 31-35: Agent Design & Training**

```
Tasks:
├─ Agent architecture design (Days 31-32):
│  ├─ Agent type: Claude 3 Sonnet (cost-optimized)
│  ├─ System prompt refinement:
│  │  ├─ Persona: "You are an expert PE financial analyst"
│  │  ├─ Task: "Analyze this company's financial health"
│  │  ├─ Context: "You have access to GL data, board minutes, audit reports"
│  │  ├─ Output format: Structured JSON with red flags, opportunities, benchmarking
│  │  ├─ Tone: Professional, data-driven, cite sources
│  │  └─ Constraints: No speculation, only cite data we have
│  │
│  ├─ Few-shot examples:
│  │  ├─ Example input: "Analyze Company A's health"
│  │  ├─ Example output: Full sample brief (JSON) showing desired format
│  │  └─ In-context learning: Improve agent performance without fine-tuning
│  │
│  ├─ Tool definitions (action groups in Bedrock Agents):
│  │  ├─ Tool 1: query_redshift
│  │  │  ├─ Description: "Query financial metrics from data warehouse"
│  │  │  ├─ Input: SQL query (agent generates)
│  │  │  ├─ Output: Structured table result
│  │  │  └─ Execution: Lambda function validates & executes query
│  │  │
│  │  ├─ Tool 2: retrieve_rag
│  │  │  ├─ Description: "Retrieve financial documents relevant to query"
│  │  │  ├─ Input: Natural language query (e.g., "revenue trends")
│  │  │  ├─ Output: Top-K document excerpts with citations
│  │  │  └─ Execution: Bedrock Knowledge Base retrieval
│  │  │
│  │  ├─ Tool 3: compute_benchmark
│  │  │  ├─ Description: "Benchmark company vs. portfolio peers"
│  │  │  ├─ Input: metric (e.g., "EBITDA margin"), company_id
│  │  │  ├─ Output: Percentile ranking, peers' values
│  │  │  └─ Execution: Lambda function queries pre-aggregated benchmark views
│  │  │
│  │  └─ Tool 4: generate_json_report
│  │     ├─ Description: "Format findings into executive brief"
│  │     ├─ Input: Raw findings, red flags, opportunities
│  │     ├─ Output: JSON brief (structured for presentation)
│  │     └─ Execution: Lambda function templates + LLM formatting
│  │
│  └─ Agent flow (orchestration):
│     ├─ User query: "What is Company A's financial health?"
│     ├─ Agent decides:
│     │  ├─ First, query_redshift() → Get last 24 months metrics
│     │  ├─ Then, retrieve_rag() → Get supporting docs
│     │  ├─ Then, compute_benchmark() → Peer comparison
│     │  ├─ Finally, generate_json_report() → Package results
│     │  └─ Reasoning: "I need multiple data sources to give complete picture"
│     └─ Output: JSON brief with narrative + structured data
│
├─ Agent implementation (Days 33-35):
│  ├─ Bedrock Agent creation:
│  │  ├─ Agent name: diligence-analyzer-v1
│  │  ├─ Model: Claude 3 Sonnet (200K context window)
│  │  ├─ Knowledge bases attached:
│  │  │  ├─ Portfolio Financial Metrics KB
│  │  │  ├─ Financial Documents KB
│  │  │  └─ Shared Industry Knowledge KB
│  │  ├─ Action groups (tools):
│  │  │  ├─ Redshift Query Tool (Lambda function: redshift-query-tool)
│  │  │  ├─ RAG Retrieval Tool (Lambda function: rag-retrieval-tool)
│  │  │  ├─ Benchmark Computation Tool (Lambda function: benchmark-tool)
│  │  │  └─ Report Generator Tool (Lambda function: report-gen-tool)
│  │  ├─ Guardrails:
│  │  │  ├─ Filter: Block any output containing credential strings
│  │  │  ├─ Pii_filter: Mask sensitive personal information if present
│  │  │  └─ Data_loss_prevention: Block attempts to export raw data
│  │  ├─ Memory: 50 session turns (maintain context across multiple queries)
│  │  └─ Temperature: 0.1 (deterministic, facts-based)
│  │
│  ├─ Lambda Tool Functions:
│  │  ├─ redshift-query-tool.py (200 lines)
│  │  │  ├─ Input validation: Whitelist allowed table names & columns
│  │  │  ├─ Query construction: Agent provides SQL, tool validates & executes
│  │  │  ├─ RLS context: Add WHERE clause for current_tenant automatically
│  │  │  ├─ Result formatting: Convert to JSON
│  │  │  └─ Error handling: Catch SQL errors, return user-friendly message
│  │  │
│  │  ├─ rag-retrieval-tool.py (150 lines)
│  │  │  ├─ Input: Natural language query
│  │  │  ├─ Bedrock Retrieve API call
│  │  │  ├─ Top-K: 5 results with similarity scores
│  │  │  ├─ Metadata filtering: Automatic tenant isolation
│  │  │  └─ Output: Formatted document excerpts + citations
│  │  │
│  │  ├─ benchmark-tool.py (100 lines)
│  │  │  ├─ Query pre-computed aggregates (Redshift views)
│  │  │  ├─ Calculate percentile: Where does company rank?
│  │  │  └─ Return: Benchmark summary + peer list
│  │  │
│  │  └─ report-gen-tool.py (250 lines)
│  │     ├─ Template: Executive Brief JSON schema
│  │     ├─ Input: Agent's findings
│  │     ├─ Structuring: Organize findings by category
│  │     └─ Output: JSON ready for presentation
│  │
│  └─ Testing & refinement:
│     ├─ Unit tests: Each tool independently
│     ├─ Integration tests: Agent calls multiple tools in sequence
│     ├─ E2E tests: Full agent execution (query → brief)
│     └─ Agent performance: Latency, token usage, accuracy
```

**Days 36-40: Agent Testing & Refinement**

```
Tasks:
├─ Accuracy Testing (Days 36-37):
│  ├─ Create test cases: 10 test companies (anonymized)
│  ├─ For each test company:
│  │  ├─ Expected red flags (manually identified by SME)
│  │  ├─ Expected opportunities (manually identified)
│  │  └─ Expected benchmark findings
│  │
│  ├─ Run agent on each test case:
│  │  ├─ Input: "What is the health of Company X?"
│  │  ├─ Output: JSON brief from agent
│  │  ├─ Compare vs. expected:
│  │  │  ├─ Did agent find the key red flags? (recall metric)
│  │  │  ├─ Are findings accurate? (precision metric)
│  │  │  ├─ Confidence score reasonable?
│  │  │  └─ Citations correct & traceable?
│  │  │
│  │  └─ Scoring:
│  │     ├─ Recall: % of expected findings found (target: >80%)
│  │     ├─ Precision: % of findings that are correct (target: >90%)
│  │     ├─ F1 score: Harmonic mean of recall & precision (target: >0.85)
│  │     └─ Manual review: Domain expert reviews output, flags issues
│  │
│  └─ Refinement:
│     ├─ If recall < 80%: Improve agent prompt, add more few-shot examples
│     ├─ If precision < 90%: Tighten tool validation, reduce hallucinations
│     └─ If F1 < 0.85: Re-iterate on agent system prompt
│
├─ Performance Testing (Day 38):
│  ├─ Latency testing:
│  │  ├─ Single agent execution (query → full brief): target <30 seconds
│  │  ├─ Tool latency breakdown:
│  │  │  ├─ query_redshift: <5 sec (data warehouse query)
│  │  │  ├─ retrieve_rag: <3 sec (vector search)
│  │  │  ├─ compute_benchmark: <2 sec (aggregation query)
│  │  │  └─ generate_report: <2 sec (JSON formatting)
│  │  ├─ Total: ~15 sec (plenty of buffer)
│  │  └─ Outliers: Capture p95, p99 latencies (identify bottlenecks)
│  │
│  ├─ Cost analysis:
│  │  ├─ Token usage: ~3000 input tokens + ~1500 output tokens per execution
│  │  ├─ Cost per execution: ~$0.03-0.05 (Claude 3 Sonnet pricing)
│  │  ├─ Annual cost (100 executions/month): ~$36-60/month (very affordable)
│  │  └─ Scaling cost: Nearly linear (more companies = more executions, but same per-execution cost)
│  │
│  └─ Scaling simulation:
│     ├─ What if 20 analysts run queries simultaneously?
│     ├─ Concurrent agent executions: 20 (Bedrock handles this)
│     ├─ Cost scaling: Linear (20x more executions = 20x cost)
│     └─ Latency: Should remain constant (managed service auto-scales)
│
├─ Security Testing (Day 39):
│  ├─ Multi-tenant isolation:
│  │  ├─ Analyst from Company A queries Company B data
│  │  ├─ Expected: Query returns "Access Denied" or no results
│  │  ├─ Test: Run SQL injection attempt (e.g., "'; DROP TABLE facts_monthly_metrics; --")
│  │  └─ Expected: Query blocked, error logged, alert triggered
│  │
│  ├─ Data leakage test:
│  │  ├─ Can agent accidentally reveal Company B data in response?
│  │  ├─ Test: Use Bedrock Guardrails to filter output
│  │  └─ Expected: Any cross-tenant data masked before returning
│  │
│  └─ Audit trail test:
│     ├─ Run agent execution → Verify audit_log entry created
│     ├─ Check: user_id, tenant_id, query, result_summary, timestamp
│     └─ Immutability test: Try to UPDATE audit log → Should fail
│
├─ User Acceptance Testing (Day 40):
│  ├─ Real analysts (from PE firm) test agent:
│  │  ├─ 2-3 analysts from finance team
│  │  ├─ Scenario: "Analyze Company A's health in preparation for board meeting"
│  │  ├─ Feedback collected:
│  │  │  ├─ Is output clear & actionable?
│  │  │  ├─ Are findings accurate?
│  │  │  ├─ Would you use this in production?
│  │  │  ├─ What's missing? (follow-up questions)
│  │  │  └─ Confidence in agent recommendations (1-10 scale)
│  │  │
│  │  └─ Target: >80% satisfaction, >8 confidence score
│  │
│  ├─ Fixes based on feedback:
│  │  ├─ Missing analysis: "Can you drill into revenue by customer?"
│  │  ├─ Unclear output: "What does this red flag mean for our decision?"
│  │  ├─ Missing context: "How does this compare to previous periods?"
│  │  └─ Iterate on agent prompt to address gaps
│  │
│  └─ Analyst sign-off:
│     ├─ "Is this agent ready for production use?"
│     ├─ Unanimous approval from test users?
│     ├─ Any remaining concerns documented
│     └─ Go/no-go decision
```

### Week 6: Analyst Portal & Approval Workflow

**Days 41-45: Web Portal & Approval Workflow**

```
Tasks:
├─ Analyst Portal Development (Days 41-43):
│  ├─ Frontend: Simple web application
│  │  ├─ Framework: React (or Vue)
│  │  ├─ Hosted: S3 + CloudFront CDN
│  │  ├─ Pages:
│  │  │  ├─ Login page: Cognito integration (OIDC flow)
│  │  │  ├─ Query page: Text input for analyst question
│  │  │  │   ├─ Company dropdown (filtered by user's access)
│  │  │  │   ├─ Analysis depth selector (brief vs. detailed)
│  │  │  │   ├─ Submit button → Calls API Gateway
│  │  │  │   └─ Loading indicator (agent processing)
│  │  │  │
│  │  │  ├─ Results page: Agent output display
│  │  │  │   ├─ Executive summary (top 3 findings)
│  │  │  │   ├─ Red flags (with severity colors)
│  │  │  │   ├─ Opportunities
│  │  │  │   ├─ Benchmarking comparison (visual chart)
│  │  │  │   ├─ Confidence score (0-100%)
│  │  │  │   ├─ Sources cited (drill-down to original documents)
│  │  │  │   ├─ [APPROVE] button → Submit approval workflow
│  │  │  │   ├─ [REQUEST REVISIONS] button → Ask agent to clarify
│  │  │  │   └─ [EXPORT] button → Download as PDF/PowerPoint
│  │  │  │
│  │  │  ├─ Audit trail page: View all agent executions
│  │  │  │   ├─ Timestamp, agent, query, approver, status
│  │  │  │   └─ Filter by company, date, agent type
│  │  │  │
│  │  │  ├─ Settings page: User preferences
│  │  │  │   ├─ Notification preferences
│  │  │  │   ├─ Default analysis depth
│  │  │  │   └─ Export preferences (format, fields)
│  │  │  │
│  │  │  └─ Help page: Docs + FAQs
│  │  │     ├─ How to use each agent
│  │  │     ├─ Interpreting red flags
│  │  │     ├─ Troubleshooting
│  │  │     └─ Support contact
│  │  │
│  │  ├─ UX/UI:
│  │  │  ├─ Clean, minimal design (analyst focus)
│  │  │  ├─ Dark mode option
│  │  │  ├─ Responsive design (desktop + tablet)
│  │  │  └─ Accessibility: WCAG 2.1 AA compliant
│  │  │
│  │  └─ Performance:
│  │     ├─ Page load: <2 sec (CDN caching)
│  │     ├─ API calls: <3 sec (agent processing)
│  │     └─ Total UX time: ~5-10 sec for complete brief
│  │
│  ├─ Approval Workflow (Days 44-45):
│  │  ├─ Flow:
│  │  │  ├─ Analyst runs agent query
│  │  │  ├─ Results displayed in portal
│  │  │  ├─ Analyst reviews output (3-5 minutes)
│  │  │  ├─ If satisfied: Click [APPROVE]
│  │  │  ├─ Workflow:
│  │  │  │  ├─ Update agent_executions table: status = 'APPROVED'
│  │  │  │  ├─ Audit log entry: who approved, when, any notes
│  │  │  │  ├─ Notify: Agent output is now locked (immutable)
│  │  │  │  └─ Email notification: "Your brief approved" + link to document
│  │  │  │
│  │  │  ├─ If not satisfied: Click [REQUEST REVISIONS]
│  │  │  ├─ Workflow:
│  │  │  │  ├─ Analyst provides revision request (text box)
│  │  │  │  ├─ Update agent_executions table: status = 'REVISION_REQUESTED'
│  │  │  │  ├─ Agent automatically re-runs with revision context
│  │  │  │  └─ Re-submit to analyst for re-review
│  │  │  │
│  │  │  └─ Manager override (CFO only):
│  │  │     ├─ CFO can FORCE_APPROVE even if analyst hasn't approved
│  │  │     ├─ Audit log: Clearly shows CFO override
│  │  │     └─ Email: Alert analyst of CFO override + rationale
│  │  │
│  │  ├─ Implementation:
│  │  │  ├─ Lambda function: approval-workflow.py
│  │  │  ├─ Input: execution_id, action (APPROVE/REVISE), notes
│  │  │  ├─ Database updates: agent_executions, audit_log
│  │  │  ├─ Notifications: SES (send emails), SNS (for other systems)
│  │  │  └─ Error handling: Transaction-safe updates (all-or-nothing)
│  │  │
│  │  └─ Testing:
│  │     ├─ Test: Analyst approves brief → status changes ✓
│  │     ├─ Test: Analyst requests revision → agent re-runs ✓
│  │     ├─ Test: CFO force-approves → audit logged ✓
│  │     ├─ Test: Immutability → Cannot modify approved brief ✓
│  │     └─ Test: Notifications → Emails sent correctly ✓
│  │
│  └─ Export functionality (Day 45):
│     ├─ Export formats:
│     │  ├─ JSON (raw data export)
│     │  ├─ CSV (results for spreadsheet)
│     │  ├─ PDF (formatted report)
│     │  └─ PowerPoint (slide deck for board presentation)
│     │
│     ├─ Implementation:
│     │  ├─ Lambda function: export-generator.py
│     │  ├─ Uses libraries:
│     │  │  ├─ python-pptx (PowerPoint generation)
│     │  │  ├─ reportlab (PDF generation)
│     │  │  └─ csv (CSV export)
│     │  ├─ Template: Brand-compliant templates for exports
│     │  └─ S3 storage: Save export for later download
│     │
│     └─ Testing:
│        ├─ Export PDF: Verify formatting, charts render ✓
│        ├─ Export PowerPoint: Verify slides are readable ✓
│        └─ Download speed: <2 sec for 20-page PDF ✓
```

### Week 7: Agent Optimization & Scale to 3-5 Companies

**Days 46-50: Agent Improvements & Multi-Company Deployment**

```
Tasks:
├─ Agent Performance Optimization (Days 46-47):
│  ├─ Token usage optimization:
│  │  ├─ Current: ~4500 tokens per execution
│  │  ├─ Optimization: Compress prompts, remove redundant context
│  │  ├─ Target: <3000 tokens per execution (33% cost reduction)
│  │  └─ Technique:
│  │     ├─ Shorten system prompt (remove verbose examples)
│  │     ├─ Use caching: Bedrock prompt caching for stable context
│  │     └─ Few-shot example compression
│  │
│  ├─ Latency optimization:
│  │  ├─ Current: ~20 sec for full brief
│  │  ├─ Target: <10 sec (2x faster)
│  │  ├─ Optimization:
│  │  │  ├─ Parallel tool execution: Query Redshift + RAG simultaneously
│  │  │  ├─ Pre-compute benchmarks: Cache common queries
│  │  │  ├─ Reduce tool calls: Agent decides fewer tools needed for simple queries
│  │  │  └─ Caching: Store recent query results (5-minute TTL)
│  │  └─ Monitoring: Track latency p50/p95/p99 over time
│  │
│  └─ Accuracy improvements:
│     ├─ Current: F1 score 0.85
│     ├─ Target: F1 > 0.90
│     ├─ Improvements:
│     │  ├─ Fine-tuning: Collected domain-specific examples from pilot
│     │  ├─ Prompt engineering: Refine system prompt based on feedback
│     │  └─ Tool validation: Better error handling → fewer halluci nations
│     └─ Continuous monitoring: Track F1 score over time (degradation detection)
│
├─ Multi-Company Onboarding (Days 48-50):
│  ├─ Company B onboarding (NetSuite):
│  │  ├─ Timeline: 1 week (shorter than Company A due to lessons learned)
│  │  ├─ Tasks:
│  │  │  ├─ Day 1: Set up NetSuite API connection
│  │  │  ├─ Day 2-3: Build ETL pipeline (similar to Company A)
│  │  │  ├─ Day 4: First ETL run, data validation
│  │  │  ├─ Day 5: Upload sample documents to Pinecone
│  │  │  ├─ Day 6: Agent testing with Company B data
│  │  │  └─ Day 7: User acceptance testing with Company B analysts
│  │  │
│  │  └─ Reusable components (speed up onboarding):
│  │     ├─ ETL template: Generic ETL pipeline (adapt source)
│  │     ├─ RLS configuration: Copy-paste for new tenant
│  │     ├─ Redshift schema: Reuse canonical schema
│  │     └─ Vector store namespace: Pinecone namespace structure
│  │
│  ├─ Company C onboarding (Oracle - legacy):
│  │  ├─ Challenge: Limited API access
│  │  ├─ Workaround: Daily CSV extract + manual upload
│  │  ├─ Timeline: 2 weeks (requires manual setup)
│  │  └─ Plan: Migrate to modern API as Company C upgrades systems
│  │
│  └─ Playbook documentation (Day 50):
│     ├─ "Onboarding a New Portfolio Company" guide
│     ├─ Step-by-step instructions (can be executed by junior engineer)
│     ├─ Estimated effort: 40 hours (5 days)
│     ├─ Estimated cost: $5K-10K in cloud infrastructure setup
│     └─ This playbook is key to scaling beyond MVP
```

### Week 8: Phase 2 Completion & Validation

**Days 51-60: Testing, Documentation, Go-Live Preparation**

```
Tasks:
├─ Final System Testing (Days 51-55):
│  ├─ End-to-end testing:
│  │  ├─ Full user flow: Login → Query → Results → Approve → Export
│  │  ├─ Test 5 realistic scenarios per company:
│  │  │  ├─ "What are the red flags for Company A?"
│  │  │  ├─ "Compare Company A's margins to peers"
│  │  │  ├─ "What customer risks does Company B face?"
│  │  │  └─ (3 more scenarios)
│  │  │
│  │  ├─ Regression testing:
│  │  │  ├─ Verify nothing broke from Phase 1 → Phase 2
│  │  │  ├─ Infrastructure stability test (72-hour soak test)
│  │  │  ├─ Database performance: Query latency under load
│  │  │  └─ Agent consistency: Same query returns similar results
│  │  │
│  │  ├─ Security testing:
│  │  │  ├─ Multi-tenant isolation: Analyst A cannot see Company B ✓
│  │  │  ├─ Authentication: Invalid token rejected ✓
│  │  │  ├─ Authorization: Analyst cannot execute DELETE queries ✓
│  │  │  ├─ RLS verification: Database enforces tenant filtering ✓
│  │  │  ├─ Encryption: Data at rest & in transit verified ✓
│  │  │  └─ Audit trail: All access logged & immutable ✓
│  │  │
│  │  └─ Load testing:
│  │     ├─ Simulate 10 concurrent analysts running queries
│  │     ├─ Agent performance under load: <15 sec per execution
│  │     ├─ Database connections: No exhaustion
│  │     └─ API Gateway throttling: Correctly limits per-tenant requests
│  │
│  ├─ Documentation (Days 56-58):
│  │  ├─ User Documentation:
│  │  │  ├─ "How to use the Diligence Agent"
│  │  │  ├─ Screenshots & step-by-step guide
│  │  │  ├─ FAQ: Common questions
│  │  │  └─ Troubleshooting: "Agent said 'Access Denied'. What do I do?"
│  │  │
│  │  ├─ Technical Documentation:
│  │  │  ├─ Data dictionary: All metrics explained
│  │  │  ├─ System architecture: Diagrams + descriptions
│  │  │  ├─ API documentation: OpenAPI/Swagger spec
│  │  │  ├─ Data flow: Step-by-step execution
│  │  │  ├─ Troubleshooting guide: Common issues & solutions
│  │  │  └─ Performance benchmarks: SLAs, latency profiles
│  │  │
│  │  ├─ Operations Runbook:
│  │  │  ├─ How to add a new analyst user
│  │  │  ├─ How to restart/scale infrastructure
│  │  │  ├─ How to debug agent failures
│  │  │  ├─ Backup & restore procedures
│  │  │  ├─ Disaster recovery runbook
│  │  │  └─ Incident response: Escalation contacts
│  │  │
│  │  └─ Training Materials:
│  │     ├─ Video tutorial (5 min): How to query agent
│  │     ├─ Live demo: Analyst Q&A with Solutions Architect
│  │     ├─ FAQs: "What is confidence score?", "How to interpret red flags?"
│  │     └─ Case study: "Here's how Company A used this agent to..."
│  │
│  ├─ Stakeholder Review (Day 59):
│  │  ├─ PE leadership review:
│  │  │  ├─ CFO: "Does this save us time?" (target: 50% time savings validated)
│  │  │  ├─ Portfolio managers: "Are findings accurate?" (>90% precision)
│  │  │  ├─ Compliance: "Does audit trail meet requirements?" ✓
│  │  │  └─ IT security: "Is multi-tenant isolation working?" ✓
│  │  │
│  │  ├─ Analyst feedback:
│  │  │  ├─ 3-5 analysts use system for 1 week
│  │  │  ├─ Feedback collected: Usability, accuracy, performance
│  │  │  ├─ Sign-off: "Ready for production use?"
│  │  │  └─ Issues logged for Phase 3 backlog
│  │  │
│  │  └─ Formal approval meeting:
│  │     ├─ Attendees: PE CFO, CTO, Lead analysts
│  │     ├─ Agenda: Review metrics, risks, next steps
│  │     ├─ Decision: Go / No-go for production deployment
│  │     └─ Sign-off: CFO approves MVP completion
│  │
│  └─ Production Deployment (Day 60):
│     ├─ Pre-flight checklist:
│     │  ├─ [ ] All tests passed (no critical bugs)
│     │  ├─ [ ] Documentation complete & reviewed
│     │  ├─ [ ] Team trained & ready to support
│     │  ├─ [ ] Incident response procedures in place
│     │  ├─ [ ] Monitoring & alerting configured
│     │  └─ [ ] Stakeholder sign-off received
│     │
│     ├─ Deployment process (Friday afternoon, 30 min):
│     │  ├─ 14:00: Final infrastructure checks (Redshift, RDS, Lambda)
│     │  ├─ 14:10: Deploy latest agent code
│     │  ├─ 14:20: Smoke test: Run 3 test queries
│     │  ├─ 14:25: Enable API Gateway traffic (remove throttle limit)
│     │  ├─ 14:30: Announce to analysts: "System live! Start using!"
│     │  └─ 15:00-17:00: On-call support (monitor for issues)
│     │
│     └─ Post-deployment:
│        ├─ Monitor for 24 hours: Error rates, latencies, usage
│        ├─ Support escalation: On-call engineer available
│        ├─ Daily standup: Review production metrics, issues
│        └─ Document: Lessons learned, improvements for Phase 3

Phase 2 Exit Criteria (Day 60):
├─ [ ] Diligence Agent production-ready & deployed
├─ [ ] MVP producing analyst briefs for 3-5 portfolio companies
├─ [ ] Time-to-insight: 3-5 days (vs. 4-6 weeks manual) ✓
├─ [ ] Analyst productivity: 50%+ time savings on due diligence prep ✓
├─ [ ] Multi-tenant isolation verified (security testing complete)
├─ [ ] Data quality: >95% (validation tests passed)
├─ [ ] All documentation complete & reviewed
├─ [ ] Team trained & ready for production support
├─ [ ] Stakeholder sign-off: MVP approved ✓
└─ [ ] Playbook documented for scaling to next portfolio companies
```

---

## PHASE 3: SCALE & OPTIMIZATION (Days 61-90)

### Objective
Bring on-board 2 additional companies; optimize costs; plan Phase 2 expansion (Scenario & VC agents)

### Weeks 9-10: Portfolio Growth & Cost Optimization

**Days 61-75: Company D & E Onboarding**

- **Timeline:** Parallel onboarding (both companies simultaneously)
- **Duration:** 2 weeks per company (reusing playbook from Phase 2)
- **Key Success Metrics:**
  - Onboarding cost < $8K per company (vs. Company A: $15K)
  - Onboarding time < 10 business days
  - All 5 companies using agent by Day 75
  
**Cost Optimization (Days 76-82):**

- **Lambda cost reduction:** Reserved capacity for agent tools (-30% cost)
- **Redshift optimization:** Switch to RA3 nodes if data grows, or maintain dc2.large for MVP
- **Vector DB savings:** Pinecone volume discount tier (negotiate at $5K+ MRR)
- **Data transfer:** VPC endpoints eliminate NAT gateway costs

**Days 83-90: Phase 3 Wrap-Up & Future Planning**

- **Final metrics validation:** 50%+ time savings achieved?
- **Cost per analysis:** Document baseline ($0.05-0.10 per brief)
- **Scaling readiness:** Can we onboard 5 more companies in Phase 2?
- **Scenario Agent MVP:** Initiate design (Days 85-90)
- **Go/no-go decision:** Expand to full PE firm or prove ROI on individual portfolio companies?

---

## 90-Day Milestone Summary

| Phase | Milestone | Success Criteria | Teams |
|-------|-----------|-----------------|-------|
| **Phase 0 (Days 1-10)** | Readiness Assessment | Data access granted, team aligned | Arch + IT |
| **Phase 1 (Days 11-30)** | Infrastructure Live | All AWS services deployed, ETL working for 1 company | DevOps + Data Eng |
| **Phase 2 (Days 31-60)** | MVP Agent Deployed | Diligence agent live, analysts running queries, 50% time savings demonstrated | ML Eng + Analytics + Product |
| **Phase 3 (Days 61-90)** | Scaled to 5 Companies | Repeatable playbook proven, all portfolio companies using agent, Phase 2 planning | Full team |

---

**Next Document:** 04_RISK_MITIGATION_FRAMEWORK.md

