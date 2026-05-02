# Project 455 — Remote Patient Monitoring

**Date:** 2026-05-02
**Slug:** `455-remote-patient-monitoring`

---

## 1. Problem Statement

Chronic disease management, post-acute recovery, and ageing-in-place programmes all require consistent, longitudinal health data that cannot be generated solely by episodic clinic visits. Wearable and connected medical devices can bridge this gap, but the raw data streams they produce must be securely aggregated, clinically interpreted, and routed to the right care team members at the right time. Without a purpose-built platform, nursing staff manually review data in disconnected portals, alert thresholds go unconfigured, and clinicians lack the complete health picture needed to intervene early.

---

## 2. Proposed Solution

A Remote Patient Monitoring (RPM) platform that securely ingests data from approved wearable and medical-grade devices (blood pressure cuffs, pulse oximeters, glucose monitors, smartwatches, ECG patches), aggregates it into a longitudinal patient record, and drives configurable clinical alerting and care team workflows. The platform integrates with EHR systems via HL7 FHIR APIs, supports asynchronous messaging and telehealth visit scheduling, and provides billing and CPT code tracking for Medicare/Medicaid RPM reimbursement.

**Core modules:**
- Device onboarding and patient enrolment portal
- Secure data ingestion (Bluetooth, cellular, patient app)
- Data aggregation, normalisation, and trend analysis
- Configurable clinical alert engine (threshold, trend, AI-assisted)
- Care team task queue and escalation workflows
- EHR integration (FHIR R4 / HL7 interfaces)
- Patient-facing mobile app with readings and messaging
- RPM billing and reimbursement tracking (CPT 99453–99458)

---

## 3. Market Landscape

2026 is characterised as a pivotal year for RPM adoption, driven by the ageing US population, rising chronic disease prevalence, and expanded Medicare reimbursement for remote monitoring services.[^1]

Key platforms and vendors:

- **HealthArc** — comprehensive RPM software covering device integration, patient monitoring, automated alerts, and CPT billing workflows, serving both enterprise health systems and smaller clinics.[^2]
- **Prevounce** — positions across chronic care management, post-acute care, and hospital-at-home programmes with a modular RPM offering.[^3]
- **ThoroughCare** — combines RPM with care management programme support and EHR workflow integration.[^4]
- **Dozee (US)** — contactless vital sign monitoring with AI-driven early warning scores, targeting hospital and home settings.[^5]
- **Academic / PMC research platforms** — the RemoteHealthConnect architecture (published PMC 2024) demonstrates wearable aggregation and custom visualisation at the research level, informing commercial platform design.[^6]

Regulatory context: RPM devices used in clinical programmes must meet FDA 510(k) clearance or De Novo requirements. Data handling is governed by HIPAA, with a growing expectation of SOC 2 Type II certification for cloud platforms.

---

## 4. Key Challenges

- **Device interoperability** — the medical wearable market remains fragmented; integrating proprietary Bluetooth profiles and vendor APIs for dozens of device models requires sustained engineering effort.
- **Data quality and noise** — consumer-grade wearables produce motion artefacts and measurement errors; clinical alert engines must incorporate confidence scoring to prevent alarm fatigue.
- **Alert fatigue** — poorly tuned thresholds generate excessive notifications that nurses learn to ignore, defeating the purpose of the platform; AI-assisted dynamic thresholds are increasingly used to personalise alert sensitivity per patient.
- **EHR integration complexity** — health systems operate diverse EHR environments (Epic, Cerner, Meditech); FHIR R4 adoption is growing but implementation quality varies widely.
- **Regulatory compliance** — HIPAA-compliant infrastructure, BAAs with all sub-processors, and FDA oversight of software as a medical device (SaMD) add significant compliance overhead.
- **Reimbursement complexity** — Medicare RPM CPT codes carry specific time-tracking and documentation requirements that the platform must automate to make programmes economically viable for care providers.

---

## 5. References

1. [10 Remote Patient Monitoring (RPM) Trends for 2026 — Dozee](https://dozee.us/blogs/top-rpm-trends/) — RPM adoption drivers and 2026 outlook.
2. [Remote Patient Monitoring (RPM): Complete 2026 Guide — HealthArc](https://www.healtharc.io/blogs/a-complete-guide-to-remote-patient-monitoring-rpm/) — platform capabilities overview.
3. [Identifying the Best Remote Patient Monitoring Companies: A 2026 Review — Prevounce Blog](https://blog.prevounce.com/identifying-the-best-remote-patient-monitoring-companies-a-2026-review-across-chronic-care-post-acute-and-hospital-at-home) — market comparison.
4. [How Does Remote Patient Monitoring Work? — ThoroughCare](https://www.thoroughcare.net/blog/how-does-remote-patient-monitoring-work) — care team workflow description.
5. [Connected Healthcare IoT: Remote Monitoring, Medical Devices and Data Challenges — IoT Business News](https://iotbusinessnews.com/2026/04/14/connected-healthcare-iot-remote-monitoring-medical-devices-and-data-challenges/) — IoT and healthcare convergence.
6. [RemoteHealthConnect: Innovating Patient Monitoring with Wearable Technology — PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11629417/) — research architecture reference.
7. [Wearable Devices in Healthcare: Complete 2026 Guide — Pi Tech](https://pi.tech/blog/wearable-technology-in-healthcare) — device landscape and clinical use cases.
