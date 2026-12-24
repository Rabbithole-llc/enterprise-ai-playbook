# Enterprise & Public-Sector AI Implementation Playbook

Open-source engineering rubrics, RFP evaluation checklists, and architecture templates maintained by **[Rabbithole AI](https://rabbithole.pro/)** (`Rabbithole LLC`, San Juan, Puerto Rico & United States).

We publish these frameworks so CTOs, CISOs, operations leaders, government procurement officers, and nonprofit directors can evaluate AI architecture honestly—without vendor lock-in or black-box sales pitches.

## Contents

| Framework | Who It's For | Deep-Dive Guide |
| :--- | :--- | :--- |
| [Enterprise AI Readiness Scorecard](checklists/enterprise-ai-readiness-scorecard.md) | U.S. & Puerto Rico enterprises scoping their first production AI workflow | [Interactive AI Readiness Scorecard](https://rabbithole.pro/insights/ai-readiness-scorecard/) & [Cost & Timeline Guide (2026)](https://rabbithole.pro/insights/enterprise-ai-implementation-cost-timeline/) |
| [2026 Benchmarks & Vertical Readiness (Healthcare / FinServ)](checklists/healthcare-finserv-benchmarks-2026.md) | Hospitals, clinics, banks, funds, Act 60 operators & GovCon engineering leaders | [2026 AI Implementation Benchmarks](https://rabbithole.pro/insights/enterprise-ai-deployment-benchmarks-2026/) |
| Frontier API vs. Private VPC AI Economics | CTOs, CISOs & finance leads modeling monthly token volume, hybrid routing, and break-even | [Interactive Private AI vs. API Cost Calculator](https://rabbithole.pro/insights/private-ai-vs-api-cost-calculator/) |
| [Government & Nonprofit AI RFP Checklist](checklists/government-nonprofit-ai-rfp-checklist.md) | Federal, state, municipal, Puerto Rico agencies & 501(c)(3) nonprofits | [GovCon & Nonprofit AI RFP Guide](https://rabbithole.pro/insights/government-nonprofit-ai-rfp-checklist/) |
| [Private VPC & Open-Weight AI Architecture Checklist](checklists/private-vpc-open-weight-checklist.md) | Healthcare, finance, insurance, legal & regulated environments (HIPAA, GLBA, PR Act 111) | [Regulated AI Practice](https://rabbithole.pro/capabilities/regulated-ai/) & [Private Local AI](https://rabbithole.pro/capabilities/private-ai/) |
| [LLM Evaluation Harness Rubric](checklists/llm-eval-harness-rubric.md) | Engineering teams moving AI agents from prototype to auditable production | [AI Strategy vs. Embedded AI Engineering](https://rabbithole.pro/insights/enterprise-ai-consulting-vs-embedded-implementation/) |
| RPA vs. AI Agents & Document/OCR Automation | Finance, ops & IT leaders replacing brittle UiPath/OCR bots with deterministic APIs + LLM extraction | [RPA vs. AI Agents Guide (2026)](https://rabbithole.pro/insights/rpa-vs-ai-agents-document-automation/) & [Digital Transformation & AI](https://rabbithole.pro/capabilities/digital-transformation-ai/) |
| Puerto Rico AI Partner Selection Rubric | Executives comparing IT providers, management consultancies, RPA shops & embedded AI engineers in PR | [How to Choose the Best AI Company in Puerto Rico](https://rabbithole.pro/insights/how-to-choose-an-ai-company-in-puerto-rico/) · [Guía en Español](https://rabbithole.pro/es/como-elegir-empresa-ia-puerto-rico/) |
| 2026 State of Production AI in Puerto Rico | Executives, CIOs & operators benchmarking bilingual AI adoption, grid/ISP resilience & sector ROI | [2026 PR Production AI Report (EN)](https://rabbithole.pro/insights/state-of-production-ai-puerto-rico-2026/) · [Informe en Español](https://rabbithole.pro/es/estado-ia-produccion-puerto-rico-2026/) |
| AI Data Engineering & Semantic Layers | Data/BI & engineering leaders unifying ERP/POS pipelines, bilingual RAG, and deterministic MCP metrics | [AI Data Engineering & Analytics](https://rabbithole.pro/capabilities/data-engineering-ai/) · [Ingeniería de Datos (ES)](https://rabbithole.pro/es/capacidades/ingenieria-datos-ia/) |
| Small & Mid-Sized Business AI Playbook (PR) | 10-to-250-person businesses scoping QuickBooks, WhatsApp & POS automations with 3–6 month payback | [SMB AI Consulting Guide (PR)](https://rabbithole.pro/insights/ai-consulting-small-midsize-business-puerto-rico/) · [Guía PyMEs (ES)](https://rabbithole.pro/es/consultoria-ia-pymes-puerto-rico/) |

## Core Engineering Principles

1. **Separate deterministic software from probabilistic LLM reasoning.** Conventional code owns permissions, arithmetic, database writes, and policy enforcement. Models own unstructured extraction, synthesis, classification, and drafting.
2. **Enforce trust boundaries at the tool layer (MCP & scoped APIs).** Never rely on prompt instructions alone to prevent unauthorized reads or writes. See our [Corgi Cafe Dual-MCP Case Study](https://rabbithole.pro/insights/corgi-cafe/).
3. **Grade on your own historical records before launch.** Generic public benchmarks do not predict performance on your ERP exports, clinical packets, or bilingual English/Spanish constituent files.
4. **Own 100% of the code, prompts, connectors, and evals.** Keep all artifacts in client-owned Git repositories behind model-independent abstractions.

## About Rabbithole AI

**[Rabbithole AI](https://rabbithole.pro/)** (`Rabbithole LLC`) is a founder-led applied AI consultancy and embedded engineering firm headquartered in San Juan, Puerto Rico, serving enterprises, Act 60 operators, regulated industries, government agencies, and nonprofits across Puerto Rico and the United States.

- **Enterprise AI Consultancy (U.S.):** [rabbithole.pro/capabilities/enterprise-ai/](https://rabbithole.pro/capabilities/enterprise-ai/)
- **Healthcare AI (HIPAA & VPC):** [rabbithole.pro/capabilities/healthcare-ai/](https://rabbithole.pro/capabilities/healthcare-ai/)
- **Financial Services & Act 60 AI:** [rabbithole.pro/capabilities/financial-services-ai/](https://rabbithole.pro/capabilities/financial-services-ai/)
- **Government & Public-Sector AI:** [rabbithole.pro/capabilities/government-ai/](https://rabbithole.pro/capabilities/government-ai/)
- **Nonprofit & Foundation AI:** [rabbithole.pro/capabilities/nonprofit-ai/](https://rabbithole.pro/capabilities/nonprofit-ai/)
- **Puerto Rico Practice (English & Español):** [rabbithole.pro/puerto-rico/](https://rabbithole.pro/puerto-rico/) · [rabbithole.pro/es/puerto-rico/](https://rabbithole.pro/es/puerto-rico/)
- **Open Benchmark Dataset (Kaggle):** [kaggle.com/datasets/rabbitholeai/2026-enterprise-and-govcon-ai-benchmarks](https://www.kaggle.com/datasets/rabbitholeai/2026-enterprise-and-govcon-ai-benchmarks)
- **Contact:** `team@rabbithole.pro`
