Generated `user-stories.md` — 12 stories across 4 epics for **pain-sentry**.

**Epics & coverage:**
- **E1 Signal Capture & Scoring** (3) — multimodal inference, bedside self-report, explainability
- **E2 Alerting & Escalation** (3) — threshold/trend alerts, alarm-fatigue suppression, escalation chain
- **E3 Opioid Stewardship** (3) — dose-vs-pain correlation, over-prescription flag, stewardship report
- **E4 Trust, Safety & Integration** (3) — FHIR bidirectional, RBAC/audit, unit config + sandbox onboarding

Totals: **0 S / 9 M / 3 L**. Each story carries 3–5 acceptance criteria and an S/M/L estimate.

Three opinionated calls baked in, flagged for the downstream PM/architect:
1. **MVP = scoring + alert + EHR + RBAC loop** (6 stories); stewardship (E3) deferred because its ROI report depends on longitudinal data the MVP must first generate.
2. **Defensible moat = explainable score + dose-vs-pain correlation** — the question existing vitals monitors/EHRs don't answer.
3. **Regulatory guardrail** — all scoring/flags kept advisory + read-only to stay clinical-decision-support and avoid SaMD/FDA autonomous-prescribing classification. This is the one boundary that can sink the product if architecture crosses it, so it's called out explicitly.

Note: the target file at `/tmp/user-stories.md` contained a prior product's stories (estate-mapper); I overwrote it with pain-sentry's.