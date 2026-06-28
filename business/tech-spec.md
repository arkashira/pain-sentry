Generated `tech-spec.md` for **pain-sentry**. Key opinionated calls for this domain:

- **PHI-first posture** — the spec assumes HIPAA reach from day one, which drives every other choice (HMAC'd MRNs, RLS + RBAC defense-in-depth, hash-chained append-only audit log, mTLS internal hop).
- **Free-tier with an honest caveat** — the $0–25/mo free stack is flagged as **synthetic/de-identified pilots only**, because Vercel Hobby/Neon/Upstash won't sign a BAA. First paying clinical customer forces a ~$300–600/mo BAA-backed migration. Calling that out now avoids a credibility hit at the validation gate.
- **AI as assist, never decider** — deterministic rules + XGBoost trend model fire alerts; Claude Haiku only triages free-text notes. An LLM as sole basis for a clinical alert is a regulatory/liability non-starter.
- **Timescale hypertables** — pain readings are time-series; this is the one infra choice that materially differs from a generic CRUD stack.
- **Opioid-stewardship surface** (`/stewardship`, `medications.mme`, MME-vs-pain divergence rule) directly serves the over-prescription hypothesis rather than just generic monitoring.

Two flags worth raising to the chain before this advances:
1. **Regulatory scope** — real-time clinical alerting may cross into FDA SaMD (Software as a Medical Device) territory. v1 spec treats it as decision-support, but validation should confirm the regulatory classification before any live-patient pilot.
2. **Alert latency SLO (<30s)** is the single product-defining metric — it's wired into the observability section as a pageable ops alert because a missed pain alert is the worst-case outcome.