# Remote Patient Monitoring — Feature & Functionality Survey

> Candidate #455 · Researched: 2026-05-07

## Solutions Analysed

| Tool | Type | Licence / Model | URL |
|------|------|-----------------|-----|
| HealthArc | Commercial SaaS | Per-patient per-month subscription | https://www.healtharc.io |
| Prevounce | Commercial SaaS | Per-patient subscription | https://www.prevounce.com |
| ThoroughCare | Commercial SaaS | Per-patient + add-on fees | https://www.thoroughcare.net |
| Biofourmis Care@Home | Commercial SaaS (enterprise) | Enterprise contract | https://biofourmis.com |
| Health Recovery Solutions (HRS) | Commercial SaaS | Per-patient subscription | https://www.healthrecoverysolutions.com |
| Rimidi (now part of HRS) | Commercial SaaS / SMART on FHIR | SaaS subscription | https://rimidi.com |
| Validic | Commercial SaaS / Data platform | Per-patient API licensing | https://www.validic.com |
| HealthSnap | Commercial SaaS | Per-patient subscription | https://healthsnap.io |

---

## Feature Analysis by Solution

### HealthArc

**Core features**
- Unified care management covering RPM, CCM, RTM, PCM, and TCM programmes in a single platform
- Device-agnostic integration: cellular devices, Bluetooth, CGMs (Dexcom, FreeStyle Libre 2)
- Automated threshold alerting and trend notifications to care teams
- Patient-facing mobile app with biometric readings and messaging
- Automated CPT billing workflows for 99453, 99454, 99457, 99458
- EHR integration via HL7 and FHIR interfaces
- Care team task queue with escalation and time-tracking
- Dedicated account managers with sub-15-minute response SLA

**Differentiating features**
- Breadth of programme types (RPM + CCM + RTM + PCM + TCM) in one platform
- Transparent, flat per-patient pricing with all features included
- Fast support SLA compared with competitors

**UX patterns**
- Clinician dashboard with patient list, alert queue, and trend charts
- Patient portal / mobile app for self-reporting and messaging
- Configurable alert thresholds per patient or programme

**Integration points**
- HL7 v2 and FHIR R4 EHR interfaces
- CGM integrations (Dexcom, FreeStyle Libre)
- Cellular RPM device ecosystem

**Known gaps**
- No published open API for custom integrations
- Weaker AI/ML analytics compared with enterprise platforms like Biofourmis

**Licence / IP notes**
- Proprietary SaaS; no open-source components disclosed

---

### Prevounce

**Core features**
- RPM and CCM programme management
- Compatible with PrevChek smart devices and third-party devices (Omron, iHealth, Dexcom)
- Automated CPT billing and reimbursement tracking
- Patient enrolment and consent management
- Clinical alert notifications

**Differentiating features**
- Focus on compliance automation for CPT documentation and time tracking
- Strong chronic care management (CCM) workflow support

**UX patterns**
- Web-based clinician portal with patient list and alert queue
- Billing dashboard showing CPT code eligibility per patient

**Integration points**
- Third-party device APIs (Omron, iHealth, Dexcom)
- EHR integration (varies by deployment)

**Known gaps**
- Slower customer support response times (48–72 hours)
- More limited programme breadth vs. HealthArc
- No disclosed AI-assisted alerting

**Licence / IP notes**
- Proprietary SaaS

---

### ThoroughCare

**Core features**
- RPM combined with care management programme support (CCM, TCM)
- EHR workflow integration
- CPT billing and reimbursement tracking including 2026 codes (99445, 99470)
- Patient enrolment and care plan management
- Automated alert generation

**Differentiating features**
- Strong care management programme orchestration beyond pure RPM
- Detailed 2026 billing guidance and code tracking

**UX patterns**
- Clinician dashboard with programme status and billing eligibility views
- Care plan templates per chronic condition

**Integration points**
- EHR integration
- Limited CGM integrations (drawback for diabetes-focused practices)

**Known gaps**
- Add-on charges for SMS, calls, and basic features that others include by default
- Limited CGM device support
- No disclosed AI predictive analytics

**Licence / IP notes**
- Proprietary SaaS

---

### Biofourmis Care@Home

**Core features**
- Continuous vital sign monitoring via medical-grade wearables
- AI-powered predictive analytics engine (Biovitals) with FDA-cleared deterioration detection
- Arrhythmia detection and fall detection
- 24/7 command centre nursing with escalation workflows
- Hospital@Home module for acute care at home
- Post-discharge remote patient management
- Virtual specialty care for longitudinal chronic disease management
- Epic EHR integration

**Differentiating features**
- Clinically validated AI predictive analytics reducing alarm fatigue via dynamic, personalised thresholds
- Full care continuum coverage: acute (Hospital@Home) → post-discharge → chronic
- Documented 70% reduction in 30-day readmissions and 38% cost reduction in deployments

**UX patterns**
- Command centre view for nursing teams monitoring multiple patients simultaneously
- Alert triage with AI-prioritised severity scores
- Single-pane-of-glass integration across emergency response, arrhythmia, fall detection, and vitals

**Integration points**
- Medical-grade wearable devices (continuous vitals)
- Epic EHR integration
- CMS Hospital@Home waiver programme compliance

**Known gaps**
- Enterprise-only deployment model; not accessible to smaller practices
- High cost of entry for hospital systems
- Limited self-serve or SMB pricing

**Licence / IP notes**
- Proprietary SaaS; Biovitals analytics engine is a proprietary AI system. FDA-cleared.

---

### Health Recovery Solutions (HRS)

**Core features**
- RPM and telehealth in one platform (PatientConnect Mobile app)
- Support for 90+ chronic conditions with condition-specific care plans
- Biometric monitoring, symptom surveys, and medication management tools
- Patient education modules with teach-back quizzes
- Virtual visit scheduling integrated with RPM data
- Automated reminders and patient engagement tools
- EHR integration with bidirectional data sync
- CPT billing and CMS reimbursement tracking
- Analytics dashboard for population-level insights

**Differentiating features**
- BYOD (Bring Your Own Device) mobile app option via PatientConnect Mobile
- Condition-specific education content library covering 90+ conditions
- Documented 75% reduction in 30-day readmissions for CHF patients

**UX patterns**
- Patient-facing mobile app with condition-tailored education content
- Clinician portal with biometric trends, survey results, and task queue
- Population analytics view for programme performance

**Integration points**
- EHR integration (bidirectional)
- Cellular and Bluetooth device compatibility
- Acquired Rimidi in 2026, adding SMART on FHIR and CDS Hooks capabilities

**Known gaps**
- Education content may require customisation for non-US care pathways
- Less AI-driven analytics compared with Biofourmis

**Licence / IP notes**
- Proprietary SaaS; acquired Rimidi (March 2026), absorbing its SMART on FHIR platform

---

### Rimidi (now part of HRS)

**Core features**
- SMART on FHIR platform launching within the EHR (Epic, Cerner, others)
- Integration with CGM devices (Dexcom, FreeStyle Libre, Eversense) directly in the EHR workflow
- Blood pressure cuffs, pulse oximeters, scales, glucometers via cellular or Bluetooth
- Configurable Clinical Decision Support (CDS) Hooks cards at point of care
- Patient Reported Outcomes (PRO) surveys
- Chronic disease management modules: Diabetes, Hypertension, Heart Failure, NAFLD/NASH, COPD, Asthma, Obesity, CKD
- RPM, CCM, and RTM programme support

**Differentiating features**
- Native SMART on FHIR architecture means all data visible within the EHR alongside labs, diagnoses, and medications — no separate portal
- Live CDS Hooks implementation providing RPM alerting, gaps-in-care notifications, and prescribing suggestions
- Superior to HL7 v2 for EHR integration speed and security

**UX patterns**
- Launches as an EHR-embedded app (no portal context switching)
- CDS cards surface at relevant clinical workflow moments
- Condition-specific problem-oriented modules

**Integration points**
- SMART on FHIR (Epic, Cerner, others)
- CDS Hooks standard
- CGM manufacturers (Dexcom, FreeStyle Libre, Eversense)
- Cellular and Bluetooth RPM devices

**Known gaps**
- Acquired by HRS in March 2026; future product roadmap uncertain
- Strong on diabetes and cardiology; narrower outside these conditions

**Licence / IP notes**
- Proprietary SaaS; SMART on FHIR and CDS Hooks are open standards used as integration methods

---

### Validic

**Core features**
- Health data aggregation platform connecting 700+ clinical and consumer devices
- REST API, Streaming API, Push Service, iOS SDK, Android SDK
- Near-real-time biometric data normalised into a single data standard
- Epic Toolbox certified for standardised RPM integration in Epic
- Oracle Cerner integration
- Generative AI RPM summaries and automated EHR progress note creation
- Wearable data API for digital health (separate product from EHR-integrated RPM)
- Persistent device integration infrastructure layer

**Differentiating features**
- Largest device ecosystem (700+ devices) with a single normalised API
- Developer-first platform with full REST and streaming API access
- Epic Toolbox certification for zero-custom-build Epic deployments
- Generative AI narrative summaries reducing clinician documentation burden

**UX patterns**
- Developer portal and API documentation (helpdocs.validic.com)
- Platform sold as infrastructure layer to health systems and digital health vendors
- Clinician-facing RPM views embedded in EHR via Epic Toolbox integration

**Integration points**
- 700+ connected devices (clinical and consumer)
- Epic (Toolbox certified), Oracle Cerner
- REST API, Streaming API, Push Service
- iOS SDK, Android SDK, React Native wrapper
- Apple HealthKit and Google Health Connect via mobile SDK

**Known gaps**
- More of a data infrastructure platform than a complete RPM workflow solution
- Requires health system or developer resources to build clinical workflows on top
- Less opinionated on care management processes (designed to be extended)

**Licence / IP notes**
- Proprietary SaaS / API platform; Epic Toolbox certification is a commercially licensed integration

---

### HealthSnap

**Core features**
- Integrated RPM and CCM platform
- Pre-configured cellular-enabled devices (blood pressure, glucose)
- Patient mobile app for data sharing and care team communication
- AI and predictive analytics for patient prioritisation and outcome prediction
- Integration with 80+ EHR systems via SMART on FHIR
- Patented Eligibility Report tool for CPT billing automation
- Generative AI-driven insights and advanced sensor support
- Revenue cycle management and billing automation

**Differentiating features**
- Patented billing eligibility automation tool
- Integration with 80+ EHR systems (broad EHR coverage)
- Documented clinical outcomes: 23.8 mmHg systolic BP reduction in hypertensive patients

**UX patterns**
- Clinician dashboard with AI-prioritised patient worklists
- Billing automation with eligibility flags per patient
- Patient mobile app with cellular device pairing

**Integration points**
- SMART on FHIR (80+ EHRs)
- Cellular RPM devices
- Gen AI analytics pipeline

**Known gaps**
- Patented billing eligibility feature may create IP concerns for open-source alternatives
- Less detail on device breadth vs. Validic

**Licence / IP notes**
- Proprietary SaaS; Eligibility Report tool is patented

---

## Cross-Cutting Feature Themes

### Table-Stakes Features
- Multi-device support: blood pressure cuffs, pulse oximeters, glucose monitors, scales, CGMs
- Automated threshold alerting with configurable rules per patient
- Patient-facing mobile app or BYOD option
- CPT billing tracking (99453, 99454, 99457, 99458, and 2026 codes 99445, 99470)
- Time tracking for clinical staff to support billing documentation
- EHR integration (at minimum HL7 v2; preferably FHIR R4)
- Encrypted data transmission (TLS) and HIPAA-compliant storage
- Patient enrolment and consent management workflows
- Care team task queue with alert acknowledgement

### Differentiating Features
- SMART on FHIR native embedding within the EHR (Rimidi model)
- Generative AI narrative summaries and EHR note automation (Validic)
- AI-powered predictive deterioration detection with dynamic thresholds (Biofourmis)
- Device ecosystem breadth via aggregation API (Validic: 700+ devices)
- CDS Hooks integration for point-of-care clinical decision support (Rimidi)
- Epic Toolbox certification for standardised deployment (Validic)
- Hospital@Home module for acute care continuity (Biofourmis)
- Multi-programme support (RPM + CCM + RTM + PCM + TCM) in one platform (HealthArc)
- Condition-specific care plans and education content libraries (HRS: 90+ conditions)

### Underserved Areas / Opportunities
- Open, self-hostable RPM infrastructure: all current leaders are proprietary SaaS; no credible open-source platform exists
- AI-native alert tuning that learns per-patient baselines without manual threshold configuration
- Interoperable device data normalisation with open standards rather than proprietary middleware
- Transparent billing automation aligned with evolving CMS rules without vendor lock-in
- Lightweight, affordable tier for small practices and rural health providers
- Native support for non-US reimbursement and care pathway frameworks
- Automated patient engagement coaching beyond simple reminders (conversational AI)
- Unified support for emerging device types: continuous ECG patches, implantable device data, ambient sensing

### AI-Augmentation Candidates
- Alert fatigue reduction: AI-driven dynamic thresholds personalised per patient rather than population-level fixed values
- Automated EHR progress note generation from RPM data streams
- Patient risk stratification and proactive escalation prioritisation
- Anomaly detection distinguishing genuine clinical events from motion artefacts
- Billing eligibility prediction: AI pre-screening which patients will qualify for which CPT codes
- Conversational patient engagement: AI-driven check-ins and symptom triage
- Deterioration forecasting: multi-signal ML models predicting adverse events 24–48 hours ahead

---

## Legal & IP Summary

All analysed platforms are proprietary commercial SaaS offerings with no open-source licensing. HealthSnap holds at least one patent on its billing eligibility tool, which could constrain open-source replication of that specific workflow. Biofourmis' Biovitals predictive analytics engine is FDA-cleared and proprietary. No open-source implementations of a full RPM platform with clinical-grade alerting were identified. The underlying standards used by these platforms (FHIR R4, SMART on FHIR, CDS Hooks, HL7 v2) are open specifications maintained by HL7 International, and building on these standards raises no IP concerns. Device Bluetooth profiles (e.g. Bluetooth SIG Health Device Profiles) are open standards, though device-specific vendor APIs may carry usage restrictions. There are no known blocking patents on core RPM workflow concepts.

---

## Recommended Feature Scope

**Must-have (MVP)**
- Device ingestion for top-5 device types: blood pressure, pulse oximetry, weight scale, glucose monitor, basic activity/step data
- Configurable alert thresholds with automated clinical notifications
- Patient mobile app (iOS and Android) with cellular and Bluetooth device pairing
- Care team dashboard with patient list, trend charts, and alert queue
- CPT time-tracking and billing report generation (99453, 99454, 99457, 99458)
- FHIR R4 patient and observation resource export for EHR integration
- HIPAA-compliant data storage with AES-256 encryption at rest and TLS in transit

**Should-have (v1.1)**
- SMART on FHIR launch capability for EHR-embedded experience
- AI-assisted dynamic alert thresholds learning per-patient baselines
- Generative AI narrative summaries of patient monitoring periods
- CGM integration (Dexcom, FreeStyle Libre) for diabetes programmes
- CDS Hooks integration for point-of-care decision support
- Multi-programme support (RPM + CCM)
- Population-level analytics dashboard

**Nice-to-have (backlog)**
- Hospital@Home acute care module
- Open REST API and webhook framework for third-party extensibility
- Conversational AI patient check-in and symptom triage
- Native support for international care pathway and billing frameworks
- Device data quality scoring and motion artefact filtering
- Automated consent and enrolment workflow with e-signature
- RTM and PCM programme modules
