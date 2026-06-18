# REQUIREMENTS.md
**Project:** pain‑sentry  
**Owner:** Axentx – Product Engineering Lead  
**Date:** 2026‑06‑18  
**Version:** 1.0  

---  

## 1. Overview  

pain‑sentry is a **real‑time AI‑driven pain monitoring system** that continuously assesses patient pain levels from multimodal sensor data (physiological signals, facial video, and self‑report inputs). When the system detects pain that exceeds clinically‑defined thresholds, it generates alerts for healthcare professionals, enabling timely intervention and helping to **reduce opioid over‑prescription**.  

The solution must be **HIPAA‑compliant**, integrate with existing Electronic Medical Record (EMR) systems (HL7/FHIR), and operate with sub‑200 ms end‑to‑end latency on typical hospital edge hardware.

---  

## 2. Functional Requirements  

| ID | Description |
|----|-------------|
| **FR‑1** | **Data Ingestion** – Continuously ingest streaming data from: <br>• Wearable physiological sensors (e.g., heart‑rate, skin conductance, respiration). <br>• Real‑time facial video (RGB/IR) from bedside cameras. <br>• Patient‑entered self‑report inputs (numeric rating scale, voice). |
| **FR‑2** | **Signal Pre‑Processing** – Apply noise‑reduction, synchronization, and feature extraction pipelines (e.g., band‑pass filtering, facial landmark detection). |
| **FR‑3** | **Pain Level Inference** – Run the AI model (served via **vLLM**) to output a **pain score** on a 0‑10 continuous scale every 1 s. |
| **FR‑4** | **Threshold Management** – Allow clinicians to configure per‑patient pain thresholds (static or dynamic) and escalation rules (e.g., “alert if pain ≥ 7 for >30 s”). |
| **FR‑5** | **Alert Generation** – When thresholds are breached, generate: <br>• Real‑time push notification to the clinician’s dashboard/mobile app. <br>• HL7/FHIR Observation resource update to the EMR. |
| **FR‑6** | **User Interface** – Provide a web‑based dashboard with: <br>• Live pain score chart per patient. <br>• Historical pain trend view (last 24 h). <br>• Alert log with acknowledgment and resolution status. |
| **FR‑7** | **Audit Trail** – Record all raw sensor streams, model inputs, inference outputs, and alerts with immutable timestamps for compliance auditing. |
| **FR‑8** | **Model Management** – Support **online model updates** (A/B testing) using the **instr‑resp** and **messages** datasets for continual improvement without downtime. |
| **FR‑9** | **Access Control** – Enforce role‑based access (clinician, nurse, admin) using OAuth2/OpenID Connect. |
| **FR‑10** | **Export & Reporting** – Generate CSV/JSON reports of pain episodes and opioid administration correlation for research and quality‑improvement teams. |

---  

## 3. Non‑Functional Requirements  

| ID | Category | Requirement |
|----|----------|-------------|
| **NFR‑1** | **Performance** | End‑to‑end latency (sensor → alert) ≤ **200 ms** for 95 % of samples under typical load (≤ 50 concurrent patients). |
| **NFR‑2** | **Scalability** | System must support **≥ 200 concurrent patients** on a single edge node; horizontal scaling to handle up to **1 000** patients across a hospital network. |
| **NFR‑3** | **Reliability** | 99.9 % uptime (≤ 8 h downtime per year). Automatic fail‑over to a secondary edge node within **5 s** of primary failure. |
| **NFR‑4** | **Security** | • All data at rest encrypted with AES‑256. <br>• In‑flight data encrypted via TLS 1.3. <br>• Compliance with **HIPAA** and **GDPR** (where applicable). |
| **NFR‑5** | **Privacy** | No raw video is persisted beyond a configurable retention window (default 24 h). Video frames are processed on‑device; only extracted features are stored. |
| **NFR‑6** | **Accuracy** | Pain score prediction **MAE ≤ 0.8** and **classification accuracy ≥ 85 %** for “moderate‑to‑severe” pain (≥ 4) on a held‑out validation set derived from the **auto** and **system‑user‑assistant** datasets. |
| **NFR‑7** | **Maintainability** | Codebase follows Axentx’s **C. Frameworks** standards; inference served via **vLLM** and structured generation via **SGLang**. Unit test coverage ≥ 80 %. |
| **NFR‑8** | **Observability** | Export Prometheus metrics (latency, error rates, GPU utilization) and logs to centralized ELK stack. |
| **NFR‑9** | **Portability** | Deployable as Docker containers (ARM64
