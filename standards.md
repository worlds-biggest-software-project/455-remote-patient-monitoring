# Standards & API Reference

> Project: Remote Patient Monitoring · Generated: 2026-05-07

---

## Industry Standards & Specifications

### ISO Standards

**ISO 13485:2016 — Medical Devices Quality Management Systems**
- URL: https://www.iso.org/standard/59752.html
- The internationally recognised QMS standard for organisations designing, manufacturing, or servicing medical devices. Required by most regulatory authorities worldwide. Any RPM platform classified as a Software as a Medical Device (SaMD) must align with ISO 13485. In 2026, FDA is updating its Quality Management System Regulation (QMSR) to align with ISO 13485:2016 for US-marketed devices.

**ISO/IEEE 11073 — Personal Health Device Communication Standards**
- URL: https://www.iso.org/committee/54960.html
- A family of standards (11073-10101 nomenclature, 11073-20601 optimised exchange protocol, device-specific profiles 11073-104xx) governing data communication between personal health devices such as blood pressure monitors, pulse oximeters, glucose meters, and ECG devices. Provides the smallest data payload of the three major RPM messaging standards, suitable for low-power Bluetooth LE devices. Compared with IHE PCD-01 and HL7 FHIR DoF, it lacks patient demographic fields, making it most suitable for device-to-gateway communication rather than EHR transmission.

**ISO/IEC 27001:2022 — Information Security Management Systems**
- URL: https://www.iso.org/standard/27001
- The global standard for information security management. Healthcare cloud platforms handling ePHI are increasingly expected to hold ISO 27001 certification alongside HIPAA compliance and SOC 2 Type II attestation. Provides a risk-based framework for access control, incident response, and audit logging relevant to RPM infrastructure.

**ISO/IEC 62304:2006+AMD1:2015 — Medical Device Software Lifecycle Processes**
- URL: https://www.iso.org/standard/38421.html
- The primary standard governing software development lifecycle processes for medical device software. Classifies software into safety classes A, B, and C based on potential patient harm. Mandates risk management integration, software unit testing, and traceability throughout the SDLC. Required by FDA for SaMD submissions and referenced in EU MDR/IVDR technical documentation. Any AI/ML component of an RPM alert engine that provides autonomous clinical recommendations will typically require Class B or C treatment.

**ISO 14971:2019 — Risk Management for Medical Devices**
- URL: https://www.iso.org/standard/72704.html
- Specifies a framework for manufacturers to identify hazards and risks associated with medical devices, including software, and implement risk controls. Required in conjunction with IEC 62304 for SaMD development. Directly relevant to RPM alert engine design where false negatives (missed deterioration) carry patient safety risk.

---

### W3C & IETF Standards

**RFC 7231 — HTTP/1.1 Semantics and Content**
- URL: https://www.rfc-editor.org/rfc/rfc7231
- Defines the semantics of HTTP methods, status codes, and headers used by all RESTful RPM APIs. The foundation for FHIR REST API interactions.

**RFC 6749 — OAuth 2.0 Authorization Framework**
- URL: https://www.rfc-editor.org/rfc/rfc6749
- The core OAuth 2.0 standard underpinning SMART on FHIR authorisation. RPM platforms must implement OAuth 2.0 with appropriate scopes, PKCE for mobile/SPA clients, and short-lived access tokens to satisfy HIPAA access control requirements.

**RFC 7519 — JSON Web Tokens (JWT)**
- URL: https://www.rfc-editor.org/rfc/rfc7519
- JWTs are used extensively in SMART on FHIR token exchanges and CDS Hooks service authentication. Required for secure inter-system communication in RPM integrations.

**W3C Web of Things (WoT) — Thing Description**
- URL: https://www.w3.org/TR/wot-thing-description/
- An emerging W3C standard describing IoT device capabilities and interaction models in machine-readable JSON-LD format. Potentially relevant for RPM device catalogues and interoperable device onboarding.

---

### Data Model & API Specifications

**HL7 FHIR R4 (4.0.1)**
- URL: https://www.hl7.org/fhir/R4/
- The dominant interoperability standard for healthcare data exchange. Key FHIR resources for RPM: `Patient`, `Observation` (vital sign profiles), `Device`, `DeviceMetric`, `DeviceUseStatement`, `Encounter`, `CarePlan`, `ServiceRequest`, `Task`, `Communication`. The 21st Century Cures Act mandates FHIR R4 API access for certified EHR systems in the US, making FHIR the minimum requirement for EHR integration.

**HL7 FHIR Personal Health Device (PHD) Implementation Guide**
- URL: https://build.fhir.org/ig/HL7/phd/
- The official HL7 implementation guide for mapping ISO/IEEE 11073 personal health device data to FHIR resources. Defines how PHD observations (blood pressure, SpO2, weight, glucose) should be represented as FHIR Observation resources with appropriate LOINC codes and units. Directly applicable to the RPM device data ingestion layer.

**HL7 FHIR R5 (5.0.0)**
- URL: https://www.hl7.org/fhir/R5/
- The current latest FHIR release (published May 2023). Introduces improved subscription mechanisms (`SubscriptionTopic`, `SubscriptionStatus`), better device modelling, and enhanced Observation profiles. Adoption is growing but most EHRs remain on R4 as of 2026; new platforms should design for R4 compatibility with R5 upgrade path.

**SMART on FHIR**
- URL: https://smarthealthit.org/ and https://hl7.org/fhir/smart-app-launch/
- Extends OAuth 2.0 for healthcare contexts, enabling EHR-embedded applications to launch with patient and user context. The standard mechanism for RPM applications that embed within Epic, Cerner, and other EHRs. Defines structured scopes (e.g. `patient/Observation.read`) and the EHR launch sequence. SMART on FHIR v2.0 is the current production-ready version, adding PKCE and granular resource scopes.

**CDS Hooks v2.0 (STU2)**
- URL: https://cds-hooks.hl7.org/2.0/
- A specification for invoking clinical decision support within EHR workflows via an HTTP webhook pattern. RPM platforms can expose CDS Hooks services that fire at clinically relevant moments (e.g. `patient-view`, `order-sign`) to surface RPM alerts, trend summaries, or care gap notifications directly inside the EHR without context switching. Based on FHIR R4. Implemented by Rimidi (now HRS) for live RPM alerting.

**IHE PCD-01 (Point of Care Device) Profile**
- URL: https://wiki.ihe.net/index.php/Personal_Health_Device_Observation_Upload
- An IHE integration profile for uploading personal health device observations via HL7 v2 ORU^R01 messages. Supports patient demographic data alongside device observations, making it suitable for gateway-to-EHR transmission. Still in use in legacy environments alongside newer FHIR approaches.

**OpenAPI 3.1**
- URL: https://spec.openapis.org/oas/v3.1.0
- The standard for documenting RESTful APIs. Any RPM platform exposing a public or partner API should provide an OpenAPI 3.1 specification to enable SDK code generation, developer portal integration, and standards compliance validation.

---

### Security & Authentication Standards

**HIPAA Security Rule (45 CFR Part 164)**
- URL: https://www.hhs.gov/hipaa/for-professionals/security/index.html
- US federal law establishing standards for protecting electronic protected health information (ePHI). Requires administrative, physical, and technical safeguards. Technical requirements include access controls, audit controls, integrity controls, and transmission security. All RPM data — biometrics, patient demographics, clinical notes — constitutes ePHI once collected.

**HITECH Act**
- URL: https://www.hhs.gov/hipaa/for-professionals/special-topics/hitech-act-enforcement-interim-final-rule/index.html
- Strengthens HIPAA enforcement and extends HIPAA obligations to business associates (sub-processors). RPM cloud platforms must execute Business Associate Agreements (BAAs) with all sub-processors (cloud providers, analytics vendors, notification services).

**NIST SP 800-53 Rev. 5 — Security and Privacy Controls**
- URL: https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final
- The comprehensive NIST catalogue of security controls. Widely used as the implementation framework for HIPAA Security Rule compliance. Key control families for RPM: Access Control (AC), Audit and Accountability (AU), System and Communications Protection (SC), Identification and Authentication (IA).

**IEC 62443-4-1 / 4-2 — Industrial Cybersecurity for Connected Devices**
- URL: https://www.iec.ch/homepage
- Cybersecurity requirements for product development (4-1) and technical security requirements for components (4-2). Referenced in medical device cybersecurity guidance from FDA and the EU MDR for connected RPM devices and their supporting software platforms.

**FDA Guidance — Cybersecurity in Medical Devices (2023)**
- URL: https://www.fda.gov/media/119933/download
- FDA's current binding guidance for pre-market cybersecurity submissions. Requires a Software Bill of Materials (SBOM), coordinated vulnerability disclosure policy, and a documented cybersecurity risk management framework. Applies to any RPM SaMD component making autonomous clinical recommendations.

**SOC 2 Type II**
- URL: https://www.aicpa.org/resources/article/soc-2-reporting-on-an-examination-of-controls-at-a-service-organization-relevant-to-security-availability-processing-integrity-confidentiality-or-privacy
- The de facto cloud security attestation standard. Enterprise health systems typically require SOC 2 Type II certification before contracting with RPM SaaS vendors. Covers the Trust Services Criteria: Security, Availability, Processing Integrity, Confidentiality, and Privacy.

---

### Regulatory Frameworks

**FDA Software as a Medical Device (SaMD) Programme**
- URL: https://www.fda.gov/medical-devices/digital-health-center-excellence/software-medical-device-samd
- FDA oversight framework for software performing medical purposes without embedded hardware. RPM alert engines that autonomously identify patient deterioration or suggest clinical actions are typically classified as SaMD requiring 510(k) clearance or De Novo review. The FDA AI/ML SaMD Action Plan (finalised December 2024) introduces Predetermined Change Control Plans (PCCPs) for adaptive AI systems.

**21st Century Cures Act (2016) — Interoperability Provisions**
- URL: https://www.congress.gov/bill/114th-congress/house-bill/34
- Mandates that certified EHR systems provide FHIR R4 API access and prohibits information blocking. Creates a legal framework requiring EHR vendors to interoperate with RPM platforms via FHIR. Also defines specific exemptions for low-risk clinical decision support software that is transparent and where clinicians retain independent review authority.

**CMS Medicare RPM Billing Rules (2026 Final Rule)**
- URL: https://www.cms.gov/medicare/physician-fee-schedule
- The updated 2026 Medicare Physician Fee Schedule establishes CPT codes 99445 (device supply, 2–15 days data) and 99470 (first 10 minutes management + required patient interaction), in addition to existing codes 99453, 99454, 99457, and 99458. Platforms must track daily data transmission counts, monthly management time, and patient interaction documentation to support billing eligibility.

---

## Similar Products — Developer Documentation & APIs

### Validic Inform Platform
- **Description:** Enterprise health IoT platform normalising data from 700+ clinical and consumer devices into a single API. Powers both standalone digital health applications and EHR-integrated RPM deployments.
- **API Documentation:** https://docs.validic.com/docs/getting-started
- **Help Docs / Platform Guide:** https://helpdocs.validic.com/
- **SDKs/Libraries:** iOS SDK, Android SDK, React Native wrapper (developer.validic.com)
- **Developer Guide:** https://helpdocs.validic.com/docs/what-is-validic
- **Standards:** REST/JSON, Streaming API, Push Service; normalised to internal Validic data schema
- **Authentication:** Token-based (HTTPS); OAuth 2.0 for user-level access

### HL7 FHIR Reference Server (HAPI FHIR)
- **Description:** Open-source Java-based FHIR server implementing the full FHIR R4 and R5 specification. Widely used as the reference implementation for RPM data repositories, capable of serving as the backend for RPM observation storage and retrieval.
- **API Documentation:** https://hapifhir.io/hapi-fhir/docs/
- **SDKs/Libraries:** HAPI FHIR Java library; community clients in Python (fhir.resources), JavaScript (fhir-kit-client), .NET (Firely SDK)
- **Developer Guide:** https://hapifhir.io/hapi-fhir/docs/server_plain/introduction.html
- **Standards:** HL7 FHIR R4 / R5; REST/JSON + XML; SMART on FHIR
- **Authentication:** SMART on FHIR (OAuth 2.0) configurable; API key optional

### Apple HealthKit
- **Description:** iOS framework providing a secure, on-device health data repository. RPM patient apps on iOS use HealthKit to access step counts, heart rate, SpO2, ECG readings, blood glucose, blood pressure, and sleep data captured by Apple Watch and third-party connected devices.
- **API Documentation:** https://developer.apple.com/documentation/healthkit
- **SDKs/Libraries:** HealthKit framework (native Swift/Objective-C); no public cloud API
- **Developer Guide:** https://developer.apple.com/health-fitness/
- **Standards:** Apple proprietary data types mapped to LOINC/SNOMED concepts; no public cloud API (local device access only)
- **Authentication:** User permission model per data type (HKAuthorizationStatus); no server-to-server OAuth

### Google Health Connect
- **Description:** Android platform for secure, on-device health data storage and inter-app sharing. Replaces the deprecated Google Fit API (deprecated July 2025). Aggregates data from Samsung Health, Fitbit, Garmin, Withings, and other Android health apps for RPM patient mobile apps.
- **API Documentation:** https://developer.android.com/health-and-fitness/guides/health-connect
- **SDKs/Libraries:** Health Connect SDK (Android Kotlin/Java); Jetpack Compose support
- **Developer Guide:** https://developer.android.com/health-and-fitness/guides/health-connect/get-started
- **Standards:** Android-native data types; no cloud API (local device access only)
- **Authentication:** Per-permission Android permission model; no OAuth

### Withings Developer API
- **Description:** REST API for accessing health data collected by Withings medical-grade connected devices: blood pressure monitors, smart scales, sleep analysers, thermometers, and hybrid smartwatches. Used for RPM device integrations in clinical programmes.
- **API Documentation:** https://developer.withings.com/api-reference/
- **SDKs/Libraries:** Official Python SDK; community libraries in JavaScript and PHP
- **Developer Guide:** https://developer.withings.com/developer-guide/
- **Standards:** REST/JSON; OAuth 2.0 for user authorisation
- **Authentication:** OAuth 2.0 (user consent flow); API key for application registration

### Dexcom Developer API
- **Description:** REST API providing access to Dexcom continuous glucose monitoring (CGM) data including real-time glucose readings, alerts, and calibration events. Critical integration for RPM programmes managing diabetes patients.
- **API Documentation:** https://developer.dexcom.com/docs
- **SDKs/Libraries:** REST/JSON; no official SDKs; community wrappers available
- **Developer Guide:** https://developer.dexcom.com/getting-started
- **Standards:** REST/JSON; OAuth 2.0
- **Authentication:** OAuth 2.0 (user authorisation code flow)

### Epic MyChart / FHIR API (Sandbox)
- **Description:** Epic's implementation of FHIR R4 for patient-facing and provider-facing application integrations. RPM platforms integrating with Epic use this API for reading/writing patient observations, scheduling encounters, and launching SMART on FHIR applications. Epic Toolbox is the certified integration path for RPM.
- **API Documentation:** https://fhir.epic.com/
- **SDKs/Libraries:** Epic's FHIR API uses standard FHIR tooling; Epic App Orchard SDK for Toolbox integrations
- **Developer Guide:** https://fhir.epic.com/Documentation
- **Standards:** HL7 FHIR R4; SMART on FHIR v2; CDS Hooks v2
- **Authentication:** SMART on FHIR (OAuth 2.0 authorisation code + PKCE; backend service JWT)

### CDS Hooks Reference Implementation
- **Description:** The HL7 CDS Hooks specification defines how EHRs invoke external CDS services at clinical workflow moments. RPM platforms can implement CDS Hooks services to surface patient monitoring alerts and risk scores within the EHR without requiring a separate portal visit.
- **API Documentation:** https://cds-hooks.hl7.org/2.0/
- **SDKs/Libraries:** Java reference implementation; community libraries in Python (py-cds-hooks), Node.js
- **Developer Guide:** https://cds-hooks.hl7.org/2.0/#overview
- **Standards:** CDS Hooks v2.0 (STU2); FHIR R4; JWT for service authentication
- **Authentication:** JWT Bearer token for service-to-service authentication; SMART on FHIR for user context

---

## Notes

**Emerging areas to monitor:**
- FHIR R5 subscription topics (`SubscriptionTopic`) offer a more robust mechanism for real-time RPM alert delivery than R4 polling; production EHR adoption is expected 2026–2027.
- The FDA's finalised AI/ML SaMD Action Plan (December 2024) introduces Predetermined Change Control Plans (PCCPs), enabling AI RPM models to be updated without new 510(k) submissions if the change is within the approved PCCP scope — significantly reducing the regulatory overhead for continuously learning alert models.
- Google Fit was deprecated July 2025; any RPM Android integrations relying on Google Fit must migrate to Health Connect.
- The CMS 2026 Physician Fee Schedule introduced CPT 99445 and 99470, replacing the previous 16-day minimum data threshold with a 2-day minimum (99445) and 16-day tier (99454). Billing automation tools must be updated to reflect these new codes.
- Bluetooth SIG Health Device Profiles (HDP) remain the dominant low-level protocol for consumer-grade RPM devices; the ISO/IEEE 11073-20601 data model sits above Bluetooth transport and maps to FHIR PHD IG resources for EHR submission.
