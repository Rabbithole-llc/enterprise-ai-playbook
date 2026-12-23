# Government & Nonprofit AI RFP Evaluation Checklist

Structured vendor evaluation rubric for U.S. federal, state, municipal, and Puerto Rico agencies as well as 501(c)(3) / 1101.01 nonprofits.

Full guide: [Government & Nonprofit AI RFP Evaluation Checklist](https://rabbithole.pro/insights/government-nonprofit-ai-rfp-checklist/)

## Mandatory Vendor Requirements

| # | Requirement | Pass Criteria | Red Flag |
| :--- | :--- | :--- | :--- |
| 1 | **Data Residency & Containment** | Supports zero-retention government/enterprise cloud endpoints AND self-hosted open-weight VPC/on-prem deployment | "Our SaaS cloud handles all data; we cannot deploy in your VPC." |
| 2 | **NIST AI RMF Alignment** | Maps controls to Govern, Map, Measure, Manage with immutable audit trails | Generic "responsible AI" marketing slide without logs |
| 3 | **Expert-Graded Evals** | Builds automated regression suite graded by agency/nonprofit staff on real historical cases | Relies on public MMLU/SWE benchmarks or manual spot checks |
| 4 | **Human-in-the-Loop Gates** | Binding decisions, denials, and citizen notices pause in code for officer sign-off | Autonomous write/send actions governed only by system prompts |
| 5 | **Bilingual EN/ES Parity** | Separate accuracy & terminology evaluation suites for English and Spanish workflows | English prompt machine-translated on the fly without domain review |
| 6 | **100% IP & Code Ownership** | All code, MCP connectors, prompts, SOPs, and evals committed to agency/nonprofit repos | Proprietary workflow builder that stops working if retainer ends |
| 7 | **Fixed-Milestone Scoping** | Modular diagnostic -> bounded build -> staff enablement aligned to grants / NAICS `541511` / `541512` / `541611` / `541690` | Open-ended 12-month time-and-materials discovery engagement |

---
*Maintained by [Rabbithole AI](https://rabbithole.pro/capabilities/government-ai/) & [Nonprofit AI Practice](https://rabbithole.pro/capabilities/nonprofit-ai/) · MIT License.*
