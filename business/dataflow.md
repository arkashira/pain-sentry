# Dataflow Architecture — pain-sentry

```
┌──────────────────────────────────────────────────────────────────────────────┐
│  EXTERNAL DATA SOURCES                          (untrusted / clinical-network) │
│  ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌──────────────┐ │
│  │ Bedside     │ │ Wearable   │ │ EHR / HL7  │ │ Infusion / │ │ Nurse manual │ │
│  │ vitals mon. │ │ PPG/HRV    │ │ FHIR feed  │ │ PCA pumps  │ │ pain scores  │ │
│  │ (HL7 v2)    │ │ (BLE→GW)   │ │ (Epic/Cer) │ │ (med admin)│ │ (mobile app) │ │
│  └─────┬───────┘ └─────┬──────┘ └─────┬──────┘ └─────┬──────┘ └──────┬───────┘ │
└────────┼───────────────┼──────────────┼──────────────┼───────────────┼─────────┘
         │ mTLS / VPN    │ TLS1.3       │ FHIR OAuth2  │ mTLS         │ OAuth2 PKCE
══════════╪═══════════════╪══════════════╪══════════════╪═══════════════╪═════════ ① AUTH BOUNDARY (DMZ ingress)
         ▼               ▼              ▼              ▼               ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│  INGESTION LAYER                                       (VPC — clinical subnet) │
│  ┌────────────────┐  ┌────────────────┐  ┌──────────────────────────────────┐ │
│  │ HL7/FHIR        │  │ Device Gateway │  │ API Gateway (Kong/Envoy)         │ │
│  │ Interface Engine│  │ MQTT broker    │  │ - rate limit / WAF / JWT verify  │ │
│  │ (Mirth/Rhapsody)│  │ (EMQX, QoS1)   │  │ - OIDC → per-tenant token        │ │
│  └───────┬────────┘  └───────┬────────┘  └────────────────┬─────────────────┘ │
│          └──────────┬────────┴────────────────────────────┘                   │
│                     ▼                                                          │
│            ┌──────────────────────┐   schema-validate + de-dupe + tag patient │
│            │ Kafka / Redpanda bus │   topics: vitals.raw, pain.raw, med.raw   │
│            └──────────┬───────────┘   (PHI encrypted at field level, KMS)     │
└───────────────────────┼────────────────────────────────────────────────────────┘
══════════════════════════╪═══════════════════════════════════════════════════════ ② AUTH BOUNDARY (service mesh mTLS, SPIFFE)
                        ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│  PROCESSING / TRANSFORM LAYER                        (VPC — compute subnet)    │
│  ┌──────────────┐  ┌───────────────────┐  ┌─────────────────────────────────┐ │
│  │ Stream proc. │  │ Feature builder   │  │ Pain Inference Service          │ │
│  │ Flink/Kafka- │→ │ - normalize 0–10  │→ │ - multimodal model (HRV+EDA+    │ │
│  │ Streams      │  │ - windowed aggr.  │  │   facial/voice opt. + med log)  │ │
│  │ (1–5s tumble)│  │ - impute/clean    │  │ - trend + opioid-risk scoring   │ │
│  └──────────────┘  └───────────────────┘  └───────────────┬─────────────────┘ │
│                                                            ▼                    │
│                                            ┌──────────────────────────────┐    │
│                                            │ Alert/Rules Engine            │   │
│                                            │ - threshold + Δ-rate + escal. │   │
│                                            │ - over-prescription guardrail │   │
│                                            └──────────────┬───────────────┘    │
└────────────────────────────────────────────────────────────┼────────────────────┘
                                                            ▼ (topics: pain.scored, alerts)
┌──────────────────────────────────────────────────────────────────────────────┐
│  STORAGE TIER                                  (encrypted at rest, KMS/CMK)    │
│  ┌────────────┐ ┌──────────────┐ ┌────────────┐ ┌───────────┐ ┌─────────────┐ │
│  │ TimescaleDB│ │ Postgres     │ │ S3/object  │ │ pgvector  │ │ Redis       │ │
│  │ vitals/pain│ │ patients,    │ │ raw waveform│ │ cohort/   │ │ live state  │ │
│  │ timeseries │ │ alerts,audit │ │ (cold,WORM) │ │ embeddings│ │ + alert TTL │ │
│  └────────────┘ └──────────────┘ └────────────┘ └───────────┘ └─────────────┘ │
└───────────────────────────────┬────────────────────────────────────────────────┘
══════════════════════════════════╪═══════════════════════════════════════════════ ③ AUTH BOUNDARY (RBAC + row-level security, per-unit scope)
                                ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│  QUERY / SERVING LAYER                                                         │
│  ┌──────────────────┐ ┌──────────────────┐ ┌──────────────────────────────┐  │
│  │ GraphQL/REST API │ │ Realtime channel │ │ Reporting / analytics API    │  │
│  │ (patient detail, │ │ WebSocket/SSE    │ │ (unit dashboards, opioid     │  │
│  │  trends, audit)  │ │ push alerts      │ │  stewardship metrics)        │  │
│  └────────┬─────────┘ └────────┬─────────┘ └──────────────┬───────────────┘  │
└───────────┼────────────────────┼──────────────────────────┼────────────────────┘
══════════════╪════════════════════╪══════════════════════════╪═══════════════════ ④ AUTH BOUNDARY (OIDC SSO + SMART-on-FHIR, MFA, audit-logged)
            ▼                    ▼                          ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│  EGRESS TO USER                                                                │
│  ┌────────────────┐ ┌────────────────┐ ┌────────────┐ ┌─────────────────────┐ │
│  │ Nurse station  │ │ Clinician      │ │ Pager/SMS/ │ │ EHR write-back      │ │
│  │ web dashboard  │ │ mobile app     │ │ Vocera/    │ │ (FHIR Observation + │ │
│  │ (unit view)    │ │ (push alerts)  │ │ Teams      │ │  flag, signed)      │ │
│  └────────────────┘ └────────────────┘ └────────────┘ └─────────────────────┘ │
└──────────────────────────────────────────────────────────────────────────────┘
```

## External data sources
- **Bedside vitals monitors** — HL7 v2 / IHE PCD over clinical VLAN; HR, SpO₂, resp rate, BP @ 1 Hz–per-minute.
- **Wearables / continuous sensors** — PPG, HRV, EDA/GSR via BLE → in-room gateway; the proxy signals for autonomic pain response.
- **EHR / FHIR** — patient demographics, active meds (esp. opioid orders), allergies, encounter context via SMART-on-FHIR (Epic/Cerner).
- **Infusion / PCA pumps** — med-admin events (dose, timestamp) for over-prescription correlation.
- **Manual pain scores** — nurse-entered NRS/FLACC/BPS from mobile app — ground-truth labels for the model.

## Ingestion layer
- **HL7/FHIR interface engine** (Mirth/Rhapsody) — protocol normalization, ADT correlation, patient-ID resolution.
- **Device gateway / MQTT broker** (EMQX, QoS 1, per-device cert) — high-frequency sensor streams.
- **API gateway** (Kong/Envoy) — WAF, rate-limit, JWT/OIDC verification, per-tenant routing.
- **Message bus** (Kafka/Redpanda) — durable buffer; topics `vitals.raw`, `pain.raw`, `med.raw`; field-level PHI encryption via KMS; ≥7-day retention for replay.

## Processing / transform layer
- **Stream processor** (Flink / Kafka-Streams) — 1–5 s tumbling windows, de-dupe, late-arrival handling.
- **Feature builder** — normalize to 0–10 pain scale, windowed aggregates, gap imputation, artifact rejection.
- **Pain inference service** — multimodal model (HRV + EDA + optional facial/vocal + med context) emitting pain estimate + trend + opioid-risk score; model versions pinned, predictions logged for audit/regulatory traceability.
- **Alert / rules engine** — absolute threshold + rate-of-change + escalation ladder; over-prescription guardrail (rising dose × low/declining pain delta → stewardship flag).

## Storage tier
- **TimescaleDB** — vitals + scored-pain timeseries (hypertable, continuous aggregates).
- **Postgres** — patients, alerts, **immutable audit log** (HIPAA §164.312(b)).
- **Object store** (S3 WORM, lifecycle to cold) — raw waveforms / model inputs for reproducibility.
- **pgvector** — patient/cohort embeddings for similar-case retrieval.
- **Redis** — live patient state + alert dedup TTL.
- All at-rest encryption via customer-managed KMS keys; backups encrypted, region-pinned for data residency.

## Query / serving layer
- **GraphQL/REST API** — patient detail, trends, audit queries; enforces row-level security scoped to care unit.
- **Realtime channel** (WebSocket/SSE) — pushes scored pain + alerts to active dashboards/devices.
- **Reporting API** — unit-level dashboards, opioid stewardship KPIs, model performance.

## Egress to user
- **Nurse-station dashboard** — unit-wide pain heatmap + active alerts.
- **Clinician mobile app** — push alerts with acknowledge/escalate.
- **Notification fan-out** — Vocera/pager/SMS/Teams for critical escalations.
- **EHR write-back** — signed FHIR `Observation` + flag back to the chart (closed loop; clinician confirmation required before write).

## Auth boundaries (numbered above)
1. **Ingress / DMZ** — device mTLS + per-source cert, FHIR OAuth2, OIDC PKCE for mobile; WAF + rate-limit. No PHI past here unencrypted.
2. **Service mesh** — mTLS + SPIFFE/SPIRE workload identity between ingestion and processing; no implicit trust.
3. **Data access** — RBAC + Postgres/Timescale row-level security scoped per unit/tenant; service accounts least-privilege, short-lived KMS grants.
4. **User edge** — OIDC SSO + SMART-on-FHIR, MFA for clinicians, every read/write audit-logged; break-glass access flagged and reviewed.

> **Opinion:** the audit log and the EHR write-back confirmation gate are non-negotiable — this product's liability surface is "AI told a nurse to under/over-medicate." Treat the inference service as advisory-only at v1 (decision support, not closed-loop dosing) to stay clear of FDA SaMD Class II until validation data justifies the regulatory lift.