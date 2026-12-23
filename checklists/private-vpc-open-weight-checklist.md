# Private VPC & Open-Weight AI Architecture Checklist

Reference architecture controls for regulated enterprises (HIPAA, GLBA, Puerto Rico Act 111 of 2005, legal privilege, and public-sector records).

Full practices: [Regulated AI](https://rabbithole.pro/capabilities/regulated-ai/) · [Private & Local AI](https://rabbithole.pro/capabilities/private-ai/)

## Architecture Controls
1. **Network Egress Lock:** Inference endpoints run inside private subnets with zero outbound internet egress to third-party foundation-model APIs.
2. **Open-Weight Model Benchmarking:** Evaluate candidate open-weight architectures (e.g., Gemma, GPT-OSS, and peers) on anonymized domain records before provisioning reserved GPUs.
3. **PII / PHI Scrubbing & RBAC:** Enforce role-based document retrieval filters BEFORE chunks enter model context—never rely on the model to "ignore" unauthorized records.
4. **Immutable Audit Logging:** Record user ID, retrieved document IDs, model checkpoint hash, prompt template version, latency, and human disposition in append-only logs.
5. **Breach & Statutory Alignment:** Document data boundaries for HIPAA Security Rule, GLBA Safeguards Rule, and Puerto Rico Act 111 of 2005 (Citizen's Information on Data Banks Security Act).

---
*Maintained by [Rabbithole AI](https://rabbithole.pro/capabilities/regulated-ai/) · MIT License.*
