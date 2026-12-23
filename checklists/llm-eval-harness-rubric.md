# Production LLM Evaluation Harness Rubric

Before shipping any enterprise, government, or regulated AI workflow to production, run a versioned evaluation harness in CI.

Deep dive: [AI Strategy Consulting vs. Embedded AI Engineering](https://rabbithole.pro/insights/enterprise-ai-consulting-vs-embedded-implementation/)

## Four Minimum Eval Dimensions
1. **Extraction & Classification Precision:** Exact-match / schema-valid field extraction scored against expert-labeled historical records.
2. **Source Grounding & Citation Fidelity:** Every factual claim must map to a retrieved source chunk; zero unsupported fabrications.
3. **Boundary & Refusal Behavior:** Adversarial test cases verify the agent refuses out-of-scope requests and escalates ambiguous edge cases to human reviewers.
4. **Deterministic Tool-Call Safety:** Mocked MCP/API tests verify valid JSON schemas, least-privilege scopes, and approval gates before any state-mutating write.

---
*Maintained by [Rabbithole AI](https://rabbithole.pro/) · MIT License.*
