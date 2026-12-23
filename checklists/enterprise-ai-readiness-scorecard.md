# Enterprise AI Readiness Scorecard (20-Point Technical Rubric)

Use this rubric before signing an enterprise AI consulting or implementation contract. Score each item `0` (Not Ready), `1` (Partial), or `2` (Production-Ready).

Full guide: [Enterprise AI Implementation Cost, Timeline & Architecture Guide (2026)](https://rabbithole.pro/insights/enterprise-ai-implementation-cost-timeline/)

## 1. Workflow & ROI Definition
- [ ] **Bounded first workflow:** One high-volume operational bottleneck selected instead of a vague "AI transformation."
- [ ] **Baseline metrics captured:** Current cycle time, error rate, and staff hours per week are measured before writing code.
- [ ] **Clear deterministic split:** Rules, math, and permissions are assigned to conventional code—not prompts.
- [ ] **Executive sponsor + domain champion:** One operator owns daily feedback and acceptance grading.

## 2. Data, APIs & Tool Boundaries
- [ ] **Clean read/write interfaces:** Target ERP, CRM, or database exposes authenticated APIs or scoped MCP tools.
- [ ] **Least-privilege credentials:** Service accounts are isolated by role; external/customer tools are separated from internal admin tools.
- [ ] **Historical golden examples available:** At least 50–100 real anonymized records exist for regression testing.
- [ ] **Document lineage preserved:** Output drafts cite exact source document IDs, page numbers, or database rows.

## 3. Security, Privacy & Model Independence
- [ ] **Data containment classified:** Workloads explicitly mapped to zero-retention enterprise APIs vs. private VPC / on-premise open-weight models.
- [ ] **Zero-training contractual guarantee:** Confirmed in vendor MSA/DPA or bypassed via self-hosted open-weight deployment.
- [ ] **Provider abstraction layer:** Model calls live behind an internal interface so models (Claude, OpenAI, Gemma, GPT-OSS) can be swapped on eval data.
- [ ] **100% client IP ownership:** All repositories, MCP servers, prompts, and evals live inside client-owned Git orgs.

## 4. Evaluation, Rollout & Ownership
- [ ] **Automated regression harness:** CI runs accuracy, citation-grounding, and refusal tests before every prompt or model update.
- [ ] **Human-in-the-loop approval gates:** High-impact external emails, writes, or determinations require explicit operator sign-off.
- [ ] **Audit logging enabled:** Every tool invocation, model version, and operator approval is logged immutably.
- [ ] **Internal staff enablement:** Runbooks and hands-on training transfer operational ownership to internal engineers and champions.

---
*Maintained by [Rabbithole AI](https://rabbithole.pro/capabilities/enterprise-ai/) · MIT License.*
