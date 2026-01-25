# Risk & Mitigation Framework
## Data Unification & AI for Private Equity Finance & M&A

---

## Executive Summary

This framework identifies the top risks in delivering a 90-day unified data & AI agent MVP for PE due diligence and value creation, and defines mitigation strategies that align with Evergreen.AI's production-grade, enterprise focus.

---

## Top Risks Overview

| # | Risk Category | Risk Description | Likelihood | Impact | Risk Level |
|---|---------------|------------------|------------|--------|-----------|
| 1 | Data | Incomplete, low-quality, or inaccessible data from portfolio companies | High | High | **Severe** |
| 2 | Security & Privacy | Cross-tenant data leak or misconfigurations in RLS/multi-tenant design | Medium | Very High | **Severe** |
| 3 | AI Accuracy & Trust | Agent hallucinations, incorrect conclusions, or missed red flags | Medium | High | **High** |
| 4 | Timeline & Scope | 90-day timeline overrun due to over-scoping or dependencies | Medium | High | **High** |
| 5 | Change Management | Analysts/CFOs not adopting the system (low trust, poor UX) | Medium | Medium | **Medium** |
| 6 | Cost & Performance | Unpredictable LLM costs or performance degradation at scale | Medium | Medium | **Medium** |
| 7 | Compliance & Auditability | Inadequate audit trails or failure to meet SOC 2/ISO expectations | Low | High | **Medium** |
| 8 | Vendor Lock-in | Over-dependence on a specific LLM/vector DB vendor | Medium | Medium | **Medium** |
| 9 | Model & Data Drift | Financial patterns or data structures change over time | Medium | Medium | **Medium** |
| 10 | Human Capital | Lack of PE domain expertise in the agent prompts & tools | Low | High | **Medium** |

---

## Detailed Risk Analysis & Mitigations

### Risk 1: Data Quality & Availability

**Description:** Portfolio companies have heterogeneous systems; some lack reliable exports/APIs. If ingestion fails or data is incomplete, downstream AI agents will underperform.

**Symptoms:**
- Missing months of financial data
- Inconsistent account mappings
- Delayed or manual exports
- Non-standard fiscal calendars

**Mitigation Strategy:**

1. **Phase 0 Data Readiness Assessment (Days 3-5)**
   - Score each portfolio company's readiness (0-100)
   - Decide initial subset (3 companies) based on highest readiness
   - Document all gaps and assign owners

2. **Canonical Schema & Mapping Layer**
   - Create explicit mapping table: `source_account_code → canonical_metric`
   - Document mapping with finance team sign-off
   - Support company-specific extensions without breaking core model

3. **Data Quality Framework**
   - Implement automated tests (null checks, range checks, reconciliation vs. ERP)
   - Assign **data quality score** per fiscal period; surface to analysts in UI
   - If a dataset scores <90, tag agent outputs as "LOW DATA CONFIDENCE" with warning in UI

4. **Fallback Paths**
   - For companies with very poor data, treat as manual/Phase 2 candidate
   - Use minimal subset of metrics for early insights while ETL improves

5. **Governance**
   - Monthly data review meeting with CFO + portfolio finance leads
   - Data issues tracked in backlog with SLAs

---

### Risk 2: Security & Tenant Isolation

**Description:** PE deals with sensitive, often confidential financial and operational data. A cross-tenant data leak is catastrophic (legal, reputational, and financial damage).

**Symptoms:**
- Analyst from Company A can see Company B metrics
- Agent response references data from another company
- Logs show cross-tenant query leakage

**Mitigation Strategy:**

1. **Defense-in-Depth Data Isolation**
   - **Database-level RLS (Aurora):** row-level policies enforced at DB layer
   - **Redshift:** use per-tenant schemas or views with explicit filters
   - **Vector store:** per-tenant namespaces with metadata filters
   - **Agents:** always pass `tenant_id` in context; verify tool enforcement

2. **Design-Time Safeguards**
   - No direct SQL from agents; use tool that validates queries
   - Strict autopolicy: agent tools must enforce `WHERE tenant_id = current_tenant`
   - Disallow arbitrary SQL generation; only parameterized, template-driven queries

3. **Testing & Certification**
   - Build automated cross-tenant penetration tests ("can Co. A see Co. B?")
   - Run before every release
   - Quarterly third-party security review focused on multi-tenant design[19][22][25]

4. **Monitoring & Alerts**
   - CloudWatch metrics for unusual access patterns (e.g., analyst reading massive volume of data)
   - Real-time alerts on suspicious activity (e.g., multiple failed RLS checks)

5. **Incident Response Plan**
   - Document response procedure for suspected data leak:
     - Immediate access revocation
     - Forensic analysis using CloudTrail, RDS audit logs
     - Notification to affected stakeholders per regulatory requirements

---

### Risk 3: AI Accuracy, Hallucinations & Trust

**Description:** If the agent makes incorrect claims, misses key red flags, or presents ungrounded conclusions, analysts will lose trust and revert to manual processes.

**Symptoms:**
- Agent suggests incorrect EBITDA
- Misinterpretation of one-time events as trends
- Agent infers synergies not supported by data
- Analysts override agent results in all cases

**Mitigation Strategy:**

1. **Human-in-the-Loop Approval (HITL)**
   - Analysts must **approve** any agent output before it is treated as official
   - Agent outputs marked as "DRAFT" until human approval

2. **Grounding in Data + Citations**
   - Agent must provide:
     - Source metrics with direct references (company, period, table)
     - Document excerpts from P&L, board minutes, audit reports
     - Rationale: Link each conclusion to explicit data

3. **Guardrail Policies**
   - Bedrock Guardrails:
     - Block speculative language ("likely", "probably") when unsupported
     - Require citations for quantitative claims
     - Restrict agent from making legal/compliance determinations

4. **Model Evaluation & Calibration**
   - Establish evaluation dataset (10-20 anonymized deals)
   - Compute precision/recall/F1 vs. human baseline
   - Use these metrics to calibrate **confidence scores** displayed to users

5. **Scope Constraints**
   - Clearly define tasks agent is good at:
     - First-pass analysis
     - Pattern recognition and summarization
   - Define tasks agent is NOT allowed to do:
     - Final valuation decisions
     - Sole source for go/no-go on deals

6. **Continuous Feedback Loop**
   - Portal allows analysts to:
     - Flag incorrect insights
     - Provide corrected interpretation
   - Feedback is logged and used to refine prompts & tool logic

---

### Risk 4: Timeline & Scope Creep (90-Day Constraint)

**Description:** Attempting to solve too many use cases or onboard too many companies within 90 days may lead to partial, unstable, or rushed delivery.

**Symptoms:**
- Multiple partially working agents, none production-ready
- Unfinished UX and missing testing
- MVP fails acceptance due to instability

**Mitigation Strategy:**

1. **Ruthless Scope Prioritization**
   - Prioritize **one core agent** (Diligence) for MVP
   - Secondary agents (Scenario, Value Creation) scoped as Phase 2
   - Focus first on 3 companies, not all 5

2. **Clear Phase Gates**
   - Do not proceed to Phase 2 until Phase 1 exit criteria met
   - Each phase has well-defined deliverables

3. **Timeboxing & Trade-offs**
   - Architectural choice: Use managed services (Bedrock, Pinecone, Redshift) instead of fully custom stack
   - Avoid building complex UI; keep portal minimal but usable

4. **Risk Buffer**
   - Reserve ~10 days (Week 8) for buffer and hardening
   - If buffer consumed early, de-scope non-critical features

5. **Transparent Communication**
   - Weekly updates to steering committee
   - Clear explanation of tradeoffs (what is in/out of scope)

---

### Risk 5: User Adoption & Change Management

**Description:** Even a technically excellent solution will fail if analysts and CFOs do not trust or integrate it into their workflows.

**Symptoms:**
- Low usage statistics
- Analysts continue with Excel/manual methods
- CFO uses agent only for demos, not real decisions

**Mitigation Strategy:**

1. **Co-Design with Analysts**
   - Involve 2-3 senior analysts in agent design & evaluation
   - Capture their workflows and mirror them in agent prompts & templates

2. **Explainability-First UX**
   - In the portal, show:
     - How each metric was derived
     - Which data sources were used
     - Why certain flags/opportunities were surfaced

3. **Training & Enablement**
   - Run live training sessions:
     - "How to use the Diligence Agent"
     - "Interpreting and challenging AI-driven insights"
   - Provide cheat sheets: example prompts, best practices

4. **Incentivize Adoption**
   - Track time saved per analyst
   - Highlight wins (e.g., "Agent flagged risk we would have missed")

5. **Iterate Based on Feedback**
   - Weekly survey in Phase 2
   - Prioritize UX improvements based on feedback (e.g., better filters, improved visualizations)

---

### Risk 6: Cost & Performance

**Description:** Uncontrolled agent usage, inefficient prompts, or poor design could lead to high LLM costs or unacceptable latency.

**Symptoms:**
- LLM bills significantly higher than expected
- Agent responses take 60+ seconds
- Redshift / RDS under heavy load during business hours

**Mitigation Strategy:**

1. **Cost Controls**
   - Quotas per user: max N queries per day; alerts when nearing threshold
   - Use cost-optimized models (Sonnet) for standard tasks; only use Opus for complex reasoning
   - Aggressive prompt optimization and caching

2. **Performance Optimization**
   - Parallelize tool calls where possible
   - Use materialized views in Redshift for pre-aggregated metrics
   - Implement asynchronous processing for heavy scenarios (user notified when ready)

3. **Monitoring & Alerts**
   - CloudWatch dashboards:
     - LLM token usage by tenant
     - Latency by agent type
   - Alerts if thresholds exceeded (e.g., >$X/day in LLM costs)

4. **Capacity Planning**
   - Model concurrency usage patterns
   - Adjust Lambda concurrency and Redshift node count accordingly

---

### Risk 7: Compliance & Auditability

**Description:** The platform must meet audit requirements (SOC 2, ISO 27001, possibly HIPAA/GDPR). Missing or incomplete audit trails are unacceptable.

**Symptoms:**
- Cannot reconstruct who made which decision
- Missing logs for specific agent outputs
- Regulators question data lineage

**Mitigation Strategy:**

1. **Robust Audit Log Schema**
   - Capture: user_id, tenant_id, query, tools invoked, data sources accessed, output summary, timestamp
   - Store in immutable table with append-only policy

2. **Full Observability**
   - CloudTrail logging all API calls
   - CloudWatch logs for all Lambda/Redshift operations
   - X-Ray for end-to-end traces

3. **Governance Alignment**
   - Map controls to SOC 2 / ISO 27001 requirements
   - Maintain configuration evidence for auditors (e.g., encryption settings, RLS policies)

4. **Periodic Audits**
   - Quarterly internal audit of access logs
   - Annual external audit readiness assessment

---

### Risk 8: Vendor Lock-in

**Description:** Heavy reliance on specific services (Bedrock, Pinecone) may create difficulties if costs, capabilities, or risk tolerance change.

**Mitigation Strategy:**

1. **Abstraction Layers**
   - Wrap LLM calls in an internal `LLMClient` interface
   - Wrap vector DB calls behind `VectorStore` abstraction

2. **Multi-Model Strategy**
   - Test at least 2 LLM families (Anthropic, OpenAI)
   - Maintain compatibility with at least one open-source model (e.g., Llama3) for future on-prem option

3. **Data Portability**
   - Store embeddings in S3 as parquet for reloading into different vector stores
   - Maintain mapping of doc_id → vector_id outside vendor-specific systems

---

### Risk 9: Model & Data Drift

**Description:** Over time, financial patterns change (e.g., new revenue streams), and models may become misaligned with current reality.

**Mitigation Strategy:**

1. **Monitoring Metrics**
   - Track agent performance over time (precision, recall, F1)
   - Monitor distribution shifts in key metrics (e.g., revenue composition)

2. **Regular Model & Prompt Review**
   - Quarterly review with domain experts
   - Update prompts and tools to reflect new business reality

3. **Data Drift Detection**
   - Use statistical tests to detect changes in distribution of core metrics
   - Trigger re-validation when drift is detected

---

### Risk 10: Domain Expertise Capture

**Description:** Even a powerful technical architecture will fail if it doesn't accurately encode PE-specific judgment, heuristics, and patterns.

**Mitigation Strategy:**

1. **Knowledge Elicitation from PE Experts**
   - Structured interviews with PE partners and senior analysts
   - Capture heuristics: debt/EBITDA thresholds, working capital rules of thumb, red flag patterns

2. **Codify in Prompts & Tools**
   - Translate heuristics into explicit instructions for agents
   - Create reusable patterns (e.g., "flag customer concentration if top 5 > 40% of revenue")

3. **Continuous Improvement Cycle**
   - Every quarter, add new patterns & examples based on real deals

---

## Risk Heat Map & Monitoring Strategy

**Heat Map:**

- **Severe:** Data quality, security/tenant isolation, AI trust
- **High:** Timeline/scope management
- **Medium:** Adoption, cost, compliance, vendor lock-in, drift, domain expertise

**Monitoring:**
- Weekly: Project dashboard (timeline, scope, major risks)
- Monthly: Security & compliance review
- Quarterly: Model & data drift review

---

**Next Document:** 05_SUCCESS_METRICS_SCALE_PATH.md

