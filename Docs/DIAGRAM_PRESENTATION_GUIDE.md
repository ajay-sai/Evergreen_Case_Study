# Diagram & Presentation Guide — Data Unification & AI for PE Finance & M&A

This guide documents each diagram in `eraser_diagrams/`, the decision points behind it, how it ties to the case study, and slide-ready copy plus Q&A. Content aligns to `02_SOLUTION_ARCHITECTURE.md` and `ARCHITECTURE_COMPLETE_DEEP_DIVE.md`.

---

## How to use this in your presentation

- Use 1–2 diagrams per section to keep the story tight.
- Pair each diagram with 3–5 crisp bullets and a short narrative.
- Always connect back to the executive mandate: **faster time-to-insight, comparability, trust/control**.

---

## Diagram 01 — System Context (C4 L1)

**File:** `eraser_diagrams/01_system_context_c4_L1.txt`

### Decision points — Diagram 01

1. **Who are the actors?** Include PE leadership, analysts, and portfolio companies to show end‑to‑end accountability.
2. **What is the system boundary?** The Evergreen.AI Platform encapsulates ingestion, AI agents, and approval workflow.
3. **What outputs matter?** Analyst briefs, scenario models, value‑creation plans, dashboards, and audit evidence.
4. **How do connections align to goals?** Each arrow maps to speed (briefs), comparability (benchmarks), and trust (audit trail).

### Connection to the case study — Diagram 01

- Establishes the mandate: unify data and deploy AI agents with human approval.
- Shows stakeholder alignment and where accountability for governance lives.

### Slide copy (paste-ready) — Diagram 01

**Title:** System Context — Who interacts with the platform

- Portfolio companies supply financial + operational data.
- Analysts and PE leadership consume AI‑assisted briefs and dashboards.
- Platform delivers due diligence, scenarios, and value‑creation outputs.
- Audit evidence is a first‑class output for governance.

### Talking points — Diagram 01

- “This diagram anchors the business view — who depends on the system and what outcomes they receive.”
- “Approval workflow is explicit because outputs must be explainable and signed off.”

### Questions to expect (and answers) — Diagram 01

- **Q:** Why separate “outputs” explicitly?  
  **A:** It forces measurable outcomes: briefs, scenarios, value‑creation, and audit artifacts — not just data storage.
- **Q:** Who owns decisions?  
  **A:** Analysts remain decision owners; AI produces drafts with traceable sources and approval gates.

---

## Diagram 02 — Container Architecture (C4 L2)

**File:** `eraser_diagrams/02_container_architecture_c4_L2.txt`

### Decision points — Diagram 02

1. **Ingestion layer** uses Glue + Lambda + EventBridge to minimize custom code.
2. **Data lake tiers** (S3 bronze/silver/gold) enforce a governed pipeline and data lineage.
3. **Warehouse split** (Redshift for analytics, Aurora for audit/metadata) supports performance and compliance.
4. **Knowledge layer** uses Bedrock KB + OpenSearch Vector for RAG, keeping AI grounded.
5. **Agent orchestration** with Bedrock AgentCore + Guardrails ensures controlled tool usage.
6. **Secrets + PrivateLink** are explicitly connected to Lambda, S3, Redshift, and Aurora for private access.
7. **Security/observability sidecars** keep isolation and audit visible in every layer.

### Connection to the case study — Diagram 02

- Shows the exact AWS‑managed services-first approach.
- Demonstrates multi‑tenant isolation and auditability by design.

### Slide copy (paste-ready) — Diagram 02

**Title:** Container Architecture — Managed services, minimal custom code

- Event‑driven ingestion into S3 bronze/silver/gold.
- Redshift analytics + Aurora audit/metadata with RLS.
- Bedrock Knowledge Bases + vector search for grounded agents.
- Bedrock AgentCore + Guardrails + Step Functions for HITL.
- Secrets Manager + PrivateLink wired for private access.
- Security and observability integrated as sidecars.

### Talking points — Diagram 02

- “This layout emphasizes AWS‑managed services for speed and control.”
- “RLS and audit logs sit alongside analytics, not after the fact.”
- “Secrets and PrivateLink are now explicit to show private, credentialed paths.”
- “Knowledge Bases handle chunking + embeddings; we don’t run a parallel custom pipeline.”

### Questions to expect (and answers) — Diagram 02

- **Q:** Why OpenSearch Serverless for vectors vs. Pinecone?  
  **A:** Both are viable; OpenSearch keeps everything in AWS for MVP compliance. Pinecone remains a viable alternative if preferred.
- **Q:** Why Aurora and Redshift both?  
  **A:** Aurora for transactional metadata/audit; Redshift for analytics and benchmarking.

---

## Diagram 03 — Data Ingestion Flow

**File:** `eraser_diagrams/03_data_ingestion_flow.txt`

### Decision points — Diagram 03

1. **Source diversity** (SAP, NetSuite, CSV) requires connector‑based ingestion.
2. **Secrets Manager** centralizes credentials and rotation.
3. **EventBridge scheduling** avoids brittle batch jobs.
4. **Glue Catalog + DQ checks** enforce governance before analytics.
5. **Raw → Processed → Curated** structure provides lineage and rollback.

### Connection to the case study — Diagram 03

- Directly supports “data unification” and “repeatable onboarding.”
- DQ checks ensure comparability for cross‑portfolio benchmarking.

### Slide copy (paste-ready) — Diagram 03

**Title:** Data Ingestion — Repeatable, governed onboarding

- Connectors pull ERP + file data into S3 raw.
- Glue transforms and cataloging with DQ gates.
- Curated data loads into Redshift + Aurora.
- Versioned data enables auditability and rollback.

### Talking points — Diagram 03

- “We treat data quality as a gate, not an afterthought.”
- “This is the repeatable onboarding pattern the mandate requires.”

### Questions to expect (and answers) — Diagram 03

- **Q:** What if a company only has CSVs?  
  **A:** Lambda ingestion + standardized mapping, then normalize into the same canonical schema.
- **Q:** How do you ensure quick onboarding?  
  **A:** Template ETL + consistent S3 partitioning + automated mapping checks.

---

## Diagram 04 — Data Lake & Warehouse Architecture

**File:** `eraser_diagrams/04_data_lake_warehouse.txt`

### Decision points — Diagram 04

1. **S3 tiers** provide raw lineage + curated analytics‑ready data.
2. **Iceberg/versioning** gives reproducibility for audit and re‑runs.
3. **Redshift** hosts canonical metrics and peer benchmarking views.
4. **Aurora** stores audit logs and metric definitions with RLS.
5. **DynamoDB cache** accelerates frequent metrics queries.

### Connection to the case study — Diagram 04

- Enables comparability: canonical metrics are the “single language.”
- Supports trust: audit logs and versioned data guarantee traceability.

### Slide copy (paste-ready) — Diagram 04

**Title:** Data Lake → Warehouse — Canonical metrics + governance

- Raw/processed/curated S3 tiers with Iceberg versioning.
- Redshift for cross‑portfolio metrics and benchmarking views.
- Aurora for audit logs and metric catalog.
- Caching layer reduces latency for analysts.

### Talking points — Diagram 04

- “This is where comparability is enforced — canonical metrics live here.”
- “Versioning means we can explain *which* data version produced any output.”

### Questions to expect (and answers) — Diagram 04

- **Q:** Why not just query S3 with Athena?  
  **A:** Redshift provides consistent performance for repeatable benchmarking and RLS‑scoped views.
- **Q:** How do you handle schema changes?  
  **A:** Glue cataloging + versioned transformations; schema evolution is controlled and auditable.

---

## Diagram 05 — Multi‑Tenant Isolation & Security

**File:** `eraser_diagrams/05_multi_tenant_security.txt`

### Decision points — Diagram 05

1. **Cognito groups → IAM roles** enforce tenant scoping at the edge.
2. **S3 prefixes, Redshift views, Aurora RLS** provide layered isolation.
3. **Guardrails + whitelisted tools** prevent agent data leakage.
4. **CloudTrail + audit logs** provide immutable compliance evidence.

### Connection to the case study — Diagram 05

- Meets the “trust & control” objective: strict tenant isolation and auditability.

### Slide copy (paste-ready) — Diagram 05

**Title:** Security & Tenant Isolation — Defense in depth

- Cognito + IAM scopes access by tenant.
- RLS at Aurora, views/schemas in Redshift, tenant prefixes in S3.
- Agent tools are whitelisted and audited.
- CloudTrail + immutable audit logs support compliance.

### Talking points — Diagram 05

- “Isolation is enforced at multiple layers: identity, storage, query, and agents.”
- “Every action produces an audit artifact.”

### Questions to expect (and answers) — Diagram 05

- **Q:** How do you prevent cross‑tenant leakage in AI responses?  
  **A:** Tenant context is mandatory in tools, RLS enforces it, and guardrails block unauthorized content.
- **Q:** Why not use separate AWS accounts per tenant?  
  **A:** Shared account with strict IAM + RLS is cost‑efficient for MVP; account‑per‑tenant is a scale‑phase option.

---

## Diagram 06 — Agent Orchestration & RAG Flow

**File:** `eraser_diagrams/06_agent_orchestration_rag.txt`

### Decision points — Diagram 06

1. **Bedrock AgentCore** orchestrates Diligence, Scenario, Value‑Creation agents.
2. **Lambda tools** enforce parameterized, whitelisted actions.
3. **RAG via Bedrock KB + OpenSearch** grounds responses in documents.
4. **Human approval via Step Functions** ensures explainability and sign‑off.

### Connection to the case study — Diagram 06

- Directly implements the AI agent scope: diligence, scenario, value creation.
- Ensures outputs are explainable and approved.

### Slide copy (paste-ready) — Diagram 06

**Title:** Agent Orchestration — Grounded, auditable intelligence

- Supervisor routes queries to specialist agents.
- Whitelisted tools query Redshift and RAG sources.
- Guardrails prevent leakage and enforce policy.
- Step Functions enables human approval of outputs.

### Talking points — Diagram 06

- “Agents are powerful, but they never touch data directly — tools enforce governance.”
- “RAG keeps outputs grounded in actual portfolio data and documents.”

### Questions to expect (and answers) — Diagram 06

- **Q:** Why use multiple agents?  
  **A:** Each agent specializes: diligence profiling, scenario modeling, value‑creation benchmarking — better accuracy and clarity.
- **Q:** How do you avoid hallucinations?  
  **A:** Retrieval‑grounded answers, tool‑based data access, and mandatory citations.

---

## Diagram 07 — Observability & Audit Trail

**File:** `eraser_diagrams/07_observability_audit.txt`

### Decision points — Diagram 07

1. **CloudWatch + X‑Ray** provide service‑level visibility.
2. **CloudTrail + Aurora audit log** ensure immutable compliance records.
3. **Tenant tags** allow per‑tenant performance and risk tracking.
4. **S3 Object Lock** supports audit retention requirements.

### Connection to the case study — Diagram 07

- Enables auditability and trust; supports SOC 2 / ISO expectations.

### Slide copy (paste-ready) — Diagram 07

**Title:** Observability & Audit — Built for compliance

- Logs, metrics, traces across API, Lambda, Redshift, and Bedrock.
- Tenant‑level observability with tagged metrics.
- Immutable audit trail in Aurora + S3 Object Lock.

### Talking points — Diagram 07

- “Every agent action is traceable and replayable.”
- “We can prove who accessed what, when, and why.”

### Questions to expect (and answers) — Diagram 07

- **Q:** How do you support audits?  
  **A:** Immutable audit log + CloudTrail evidence + versioned data lineage.
- **Q:** What if performance degrades?  
  **A:** SLO dashboards and alarms drive scaling and incident response.

---

## Diagram 08 — End‑to‑End Request Flow (Sequence)

**File:** `eraser_diagrams/08_end_to_end_sequence.txt`

### Decision points — Diagram 08

1. **JWT validation** at API Gateway ensures tenant context.
2. **Lambda router** enforces authorization and tool scope.
3. **Bedrock AgentCore** triggers tools; guardrails check outputs.
4. **Audit logging** occurs at every step.
5. **Human approval** is required before outputs are finalized.

### Connection to the case study — Diagram 08

- Demonstrates explainable, governed workflows from query to brief.

### Slide copy (paste-ready) — Diagram 08

**Title:** End‑to‑End Flow — From query to approved brief

- Authenticated analyst query → tenant‑scoped routing.
- Agent calls data tools and RAG sources.
- Audit log captures each action.
- Analyst approval gates final output.

### Talking points — Diagram 08

- “Sequence makes the governance explicit — no hidden steps.”
- “Approval workflow preserves analyst ownership.”

### Questions to expect (and answers) — Diagram 08

- **Q:** Where does tenant isolation happen?  
  **A:** At auth (JWT), IAM roles, RLS in databases, and vector namespace filters.
- **Q:** What if the agent is wrong?  
  **A:** Output stays in draft until analyst approves or requests revision.

---

## Diagram 09 — End‑to‑End Architecture (Unified Data + Agents)

**File:** `eraser_diagrams/09_end_to_end_architecture.txt`

### Decision points — Diagram 09

1. **Tie business objectives** directly to architecture components.
2. **Unified ingestion and data lake** provide standardized inputs.
3. **Warehouse + knowledge base** provide structured and unstructured context.
4. **Agent orchestration** turns data into action with approval gates.
5. **Security + observability** are pervasive, not bolt‑on.

### Connection to the case study — Diagram 09

- This is the summary architecture used to explain the solution end‑to‑end.

### Slide copy (paste-ready) — Diagram 09

**Title:** Unified Architecture — Data → Intelligence → Governance

- Managed ingestion and governance pipeline.
- Canonical metrics enable cross‑portfolio comparability.
- Bedrock agents produce explainable briefs and scenarios.
- Tenant isolation, audit trail, and observability built‑in.

### Talking points — Diagram 09

- “Everything maps to the mandate: speed, comparability, trust.”
- “This view is what execs should remember.”

### Questions to expect (and answers) — Diagram 09

- **Q:** What’s the minimum for MVP?  
  **A:** Ingestion + Redshift/Aurora + Diligence Agent + approval workflow.
- **Q:** How do you scale beyond MVP?  
  **A:** Add more tenants with the same onboarding playbook; expand agents in Phase 2.

---

## Presentation deliverables — slide‑ready content

### Problem framing & assumptions

**Title:** Problem framing — Why this matters now

- PE diligence is slowed by manual data wrangling and inconsistent metrics.
- Cross‑portfolio benchmarking is impossible without a canonical model.
- Governance requirements demand explainable, auditable AI outputs.
- Assumption: portfolio data is accessible; MVP targets 3–5 companies.

### Plan/solution (program plan & architecture)

**Title:** Plan & solution — Managed services, governed AI

- Event‑driven ingestion into S3 bronze/silver/gold.
- Redshift + Aurora enforce canonical metrics and audit trails.
- Bedrock AgentCore powers Diligence, Scenario, Value‑Creation agents.
- Human‑in‑the‑loop approvals ensure trust and compliance.

### 90‑day roadmap (Day‑30/60/90; use cases)

**Title:** 90‑day roadmap — Outcomes by Day 30/60/90

- **Day 30:** Data foundation live; first company onboarded with DQ gates.
- **Day 60:** Diligence Agent produces analyst briefs; approval workflow in place.
- **Day 90:** 3–5 companies onboarded; repeatable onboarding playbook proven.

### Top risks & mitigations

**Title:** Risks & mitigations — De‑risk the MVP

- **Data quality:** readiness assessment + automated DQ checks.
- **Tenant isolation:** RLS + IAM + vector namespaces + guardrails.
- **AI trust:** grounded RAG + citations + analyst approval.
- **Timeline risk:** strict scope and phased gates.

### Success metrics

**Title:** Success metrics — Prove value fast

- ≥50% reduction in time‑to‑insight (weeks → days).
- ≥90% accuracy in agent outputs with citations.
- 0 cross‑tenant access violations.
- Analyst adoption ≥70% by end of MVP.

### Scale path

**Title:** Scale path — From MVP to platform

- Expand from 3–5 to 10–15 companies using the same onboarding playbook.
- Add Scenario and Value‑Creation agents in Phase 2.
- Mature cost controls, SLAs, and compliance audits.

---

## Deep‑dive readiness map (when asked)

- **Security:** RLS policies, IAM role scoping, KMS encryption, audit immutability.
- **Data quality:** DQ checks, lineage, versioned data in S3.
- **AI safety:** tool whitelisting, guardrails, citations, approval workflow.
- **Performance:** Redshift MVs, DynamoDB caching, Lambda concurrency.

---

## Notes for live Q&A

- Anchor every answer to the executive mandate: **speed, comparability, trust**.
- Use the “Managed AWS first” principle for cost‑efficiency and delivery speed.
- Emphasize repeatable onboarding as the scaling engine.
