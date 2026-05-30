# Data Model Suggestion 3: Hybrid Relational + Document (PostgreSQL with JSONB)

## Overview

This model takes a pragmatic middle path: use normalized relational tables for data with stable, well-understood structure (patients, providers, organizations, billing periods, care teams) and JSONB columns for data that is inherently variable, device-specific, or likely to evolve rapidly (observation values, device metadata, alert rule configurations, AI model outputs). Everything lives in a single PostgreSQL database, avoiding the operational complexity of polyglot persistence while gaining the flexibility traditionally associated with document databases.

The key insight driving this design is that RPM data has two distinct characters:

1. **Stable core entities**: Patients, providers, organizations, programme enrolments, and billing structures change infrequently and follow well-defined schemas. These benefit from relational constraints, foreign keys, and typed columns.

2. **Variable clinical data**: A blood pressure reading has systolic and diastolic components. A CGM reading has a glucose value and a trend arrow. An ECG patch produces waveform data. A spirometer produces FEV1, FVC, and PEF values. A sleep tracker produces sleep stages, duration, and interruptions. Rather than adding columns for every device type (the "wide table" problem) or using Entity-Attribute-Value patterns (slow and hard to query), JSONB columns store device-specific values in a structured but flexible format.

PostgreSQL's JSONB support is mature: GIN indexes enable fast querying into JSON structures, partial indexes can target specific observation types, and JSON path expressions provide SQL-native access to nested values. This gives the query flexibility of a document database without leaving the relational ecosystem.

---

## Technology Stack

| Component | Technology | Rationale |
|-----------|-----------|-----------|
| Database | PostgreSQL 16+ | Single database for both relational and document data |
| JSONB Indexing | GIN indexes, JSON path expressions | Fast queries into flexible columns |
| Encryption | pgcrypto + volume encryption | AES-256 for PHI, volume-level defense in depth |
| Audit | pgAudit + trigger-based change capture | HIPAA-compliant access and modification logging |
| Partitioning | Declarative partitioning + pg_partman | Time-based partitioning for observations |
| Full-text Search | PostgreSQL tsvector or pg_trgm | Search across patient notes and messages |
| Application ORM | Any (Prisma, SQLAlchemy, TypeORM) | JSONB is well-supported by modern ORMs |

---

## Complete Schema Definition

### Core Relational Tables (Stable Structure)

```sql
-- =============================================================================
-- ORGANIZATIONS: Stable relational structure
-- =============================================================================
CREATE TABLE organizations (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name                VARCHAR(255) NOT NULL,
    type                VARCHAR(50) NOT NULL CHECK (type IN (
                            'health_system', 'physician_practice',
                            'home_health_agency', 'clinic', 'hospital'
                        )),
    npi                 VARCHAR(10) UNIQUE,
    tax_id              VARCHAR(20),
    timezone            VARCHAR(50) NOT NULL DEFAULT 'America/New_York',
    is_active           BOOLEAN NOT NULL DEFAULT true,

    -- Variable org settings in JSONB
    settings            JSONB NOT NULL DEFAULT '{}',
    /*  settings structure:
        {
            "address": { "line1", "line2", "city", "state", "zip" },
            "contact": { "phone", "fax", "email", "website" },
            "ehr_config": {
                "system": "epic",
                "fhir_endpoint": "https://...",
                "client_id": "...",
                "smart_launch_url": "...",
                "supported_resources": ["Patient", "Observation", "Device"]
            },
            "billing_config": {
                "default_place_of_service": "11",
                "billing_npi": "...",
                "tax_id": "..."
            },
            "alert_defaults": {
                "cooldown_minutes": 60,
                "auto_escalation_minutes": 120
            }
        }
    */

    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- =============================================================================
-- PATIENTS: Relational core + JSONB for variable demographics and preferences
-- =============================================================================
CREATE TABLE patients (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL REFERENCES organizations(id),
    mrn                 VARCHAR(50) NOT NULL,
    fhir_patient_id     VARCHAR(255),

    -- Core demographics (always present, frequently queried)
    first_name          VARCHAR(100) NOT NULL,
    last_name           VARCHAR(100) NOT NULL,
    date_of_birth       DATE NOT NULL,
    gender              VARCHAR(20) NOT NULL CHECK (gender IN (
                            'male', 'female', 'other', 'unknown'
                        )),

    -- Status and risk (frequently filtered/sorted)
    status              VARCHAR(20) NOT NULL DEFAULT 'active' CHECK (status IN (
                            'active', 'paused', 'disenrolled', 'deceased'
                        )),
    enrollment_date     DATE NOT NULL,
    disenrollment_date  DATE,
    risk_score          NUMERIC(5,2),
    risk_tier           VARCHAR(20) CHECK (risk_tier IN (
                            'low', 'moderate', 'high', 'critical'
                        )),

    -- Encrypted PHI
    ssn_encrypted       BYTEA,

    -- Variable patient data in JSONB
    contact_info        JSONB NOT NULL DEFAULT '{}',
    /*  contact_info structure:
        {
            "email": "...",
            "phone_primary": "...",
            "phone_secondary": "...",
            "address": { "line1", "line2", "city", "state", "zip" },
            "preferred_language": "en",
            "preferred_contact_method": "phone",
            "emergency_contact": {
                "name": "...",
                "phone": "...",
                "relationship": "spouse"
            }
        }
    */

    -- Diagnoses as JSONB array (queried frequently but structure varies)
    diagnoses           JSONB NOT NULL DEFAULT '[]',
    /*  diagnoses structure:
        [
            {
                "icd10_code": "I10",
                "description": "Essential hypertension",
                "is_primary": true,
                "diagnosed_date": "2024-03-15",
                "status": "active"
            },
            {
                "icd10_code": "E11.65",
                "description": "Type 2 diabetes mellitus with hyperglycemia",
                "is_primary": false,
                "diagnosed_date": "2023-08-20",
                "status": "active"
            }
        ]
    */

    -- Patient preferences and app settings
    preferences         JSONB NOT NULL DEFAULT '{}',
    /*  preferences structure:
        {
            "notification_preferences": {
                "push_enabled": true,
                "sms_enabled": true,
                "email_enabled": false,
                "quiet_hours": { "start": "22:00", "end": "07:00" }
            },
            "reading_schedule": {
                "blood_pressure": { "times_per_day": 2, "preferred_times": ["08:00", "20:00"] },
                "blood_glucose": { "times_per_day": 4 },
                "weight": { "times_per_day": 1, "preferred_times": ["07:00"] }
            },
            "display_units": {
                "weight": "lbs",
                "temperature": "fahrenheit",
                "glucose": "mg/dL"
            }
        }
    */

    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organization_id, mrn)
);

CREATE INDEX idx_patients_org_status ON patients(organization_id, status);
CREATE INDEX idx_patients_risk ON patients(risk_tier, risk_score DESC) WHERE status = 'active';
CREATE INDEX idx_patients_fhir ON patients(fhir_patient_id) WHERE fhir_patient_id IS NOT NULL;

-- GIN index for querying diagnoses JSONB
CREATE INDEX idx_patients_diagnoses ON patients USING GIN (diagnoses jsonb_path_ops);

-- Example queries enabled by this index:
-- Find all patients with hypertension:
--   SELECT * FROM patients WHERE diagnoses @> '[{"icd10_code": "I10"}]';
-- Find patients with a specific primary diagnosis:
--   SELECT * FROM patients WHERE diagnoses @> '[{"icd10_code": "E11.65", "is_primary": true}]';

-- =============================================================================
-- PROVIDERS: Relational with JSONB for credentials and specialties
-- =============================================================================
CREATE TABLE providers (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL REFERENCES organizations(id),
    npi                 VARCHAR(10) UNIQUE,
    first_name          VARCHAR(100) NOT NULL,
    last_name           VARCHAR(100) NOT NULL,
    email               VARCHAR(255) NOT NULL,
    role                VARCHAR(50) NOT NULL CHECK (role IN (
                            'physician', 'nurse_practitioner', 'registered_nurse',
                            'licensed_practical_nurse', 'care_coordinator',
                            'medical_assistant', 'pharmacist', 'dietitian',
                            'social_worker', 'administrator'
                        )),
    is_billing_provider BOOLEAN NOT NULL DEFAULT false,
    is_active           BOOLEAN NOT NULL DEFAULT true,
    fhir_practitioner_id VARCHAR(255),

    -- Variable provider data
    profile             JSONB NOT NULL DEFAULT '{}',
    /*  profile structure:
        {
            "phone": "...",
            "specialty": "internal_medicine",
            "license_number": "...",
            "license_state": "CA",
            "credentials": ["MD", "FACP"],
            "notification_preferences": {
                "alert_channels": ["push", "sms"],
                "escalation_channels": ["phone"]
            },
            "working_hours": {
                "monday": { "start": "08:00", "end": "17:00" },
                "tuesday": { "start": "08:00", "end": "17:00" }
            }
        }
    */

    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### Care Teams (Relational)

```sql
-- =============================================================================
-- CARE TEAMS: Pure relational — relationships are the core data
-- =============================================================================
CREATE TABLE care_teams (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    patient_id          UUID NOT NULL REFERENCES patients(id),
    name                VARCHAR(255),
    status              VARCHAR(20) NOT NULL DEFAULT 'active',
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE care_team_members (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    care_team_id        UUID NOT NULL REFERENCES care_teams(id),
    provider_id         UUID NOT NULL REFERENCES providers(id),
    role                VARCHAR(50) NOT NULL,
    is_primary          BOOLEAN NOT NULL DEFAULT false,
    start_date          DATE NOT NULL DEFAULT CURRENT_DATE,
    end_date            DATE,
    UNIQUE (care_team_id, provider_id)
);

CREATE INDEX idx_care_team_members_provider ON care_team_members(provider_id);
```

### Devices (Relational + JSONB for Device-Specific Metadata)

```sql
-- =============================================================================
-- DEVICE TYPES: Catalogue with JSONB for device-specific capabilities
-- =============================================================================
CREATE TABLE device_types (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name                VARCHAR(100) NOT NULL,
    category            VARCHAR(50) NOT NULL CHECK (category IN (
                            'blood_pressure_cuff', 'pulse_oximeter', 'weight_scale',
                            'glucose_monitor', 'cgm', 'ecg_patch', 'thermometer',
                            'activity_tracker', 'spirometer', 'peak_flow_meter',
                            'sleep_tracker', 'wearable_patch'
                        )),
    manufacturer        VARCHAR(100),
    model               VARCHAR(100),
    connectivity        VARCHAR(20) NOT NULL,
    is_active           BOOLEAN NOT NULL DEFAULT true,

    -- Device-specific capabilities and config in JSONB
    capabilities        JSONB NOT NULL DEFAULT '{}',
    /*  capabilities structure varies by device category:

        Blood pressure cuff:
        {
            "ieee_11073_profile": "10407",
            "fda_clearance": "K201234",
            "supported_loinc_codes": ["85354-9", "8480-6", "8462-4", "8867-4"],
            "measurement_interval_seconds": null,
            "bluetooth_service_uuid": "1810",
            "battery_type": "AAA",
            "cuff_sizes": ["small", "medium", "large"],
            "irregular_heartbeat_detection": true,
            "memory_readings": 120
        }

        CGM:
        {
            "ieee_11073_profile": "10425",
            "fda_clearance": "P160002",
            "supported_loinc_codes": ["2339-0", "2345-7"],
            "measurement_interval_seconds": 300,
            "sensor_wear_days": 14,
            "warm_up_hours": 1,
            "trend_arrows": true,
            "rate_of_change": true,
            "predictive_alerts": true,
            "api_integration": {
                "provider": "dexcom",
                "api_version": "v3",
                "data_share_supported": true
            }
        }

        ECG patch:
        {
            "supported_loinc_codes": ["8867-4", "76282-3"],
            "measurement_interval_seconds": 1,
            "leads": 1,
            "sampling_rate_hz": 250,
            "storage_hours": 336,
            "arrhythmia_detection": ["afib", "bradycardia", "tachycardia"],
            "waveform_format": "SCP-ECG"
        }
    */

    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- =============================================================================
-- PATIENT DEVICES: Assignment with JSONB for runtime state
-- =============================================================================
CREATE TABLE patient_devices (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    patient_id          UUID NOT NULL REFERENCES patients(id),
    device_type_id      UUID NOT NULL REFERENCES device_types(id),
    serial_number       VARCHAR(100),
    status              VARCHAR(20) NOT NULL DEFAULT 'active' CHECK (status IN (
                            'active', 'inactive', 'returned', 'lost', 'malfunctioning'
                        )),
    assigned_date       DATE NOT NULL,
    returned_date       DATE,
    fhir_device_id      VARCHAR(255),

    -- Runtime device state in JSONB (updated frequently)
    device_state        JSONB NOT NULL DEFAULT '{}',
    /*  device_state structure:
        {
            "mac_address": "AA:BB:CC:DD:EE:FF",
            "firmware_version": "3.2.1",
            "battery_level": 85,
            "last_sync_at": "2026-05-24T14:30:00Z",
            "signal_strength_dbm": -45,
            "pairing_status": "paired",
            "last_error": null,
            "calibration": {
                "last_calibrated_at": "2026-05-20T08:00:00Z",
                "calibration_due_at": "2026-06-20T08:00:00Z"
            },
            "sensor_info": {  // CGM-specific
                "sensor_inserted_at": "2026-05-15T10:00:00Z",
                "sensor_expires_at": "2026-05-29T10:00:00Z",
                "warmup_complete": true
            }
        }
    */

    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_patient_devices_patient ON patient_devices(patient_id, status);
CREATE INDEX idx_patient_devices_sync ON patient_devices
    USING GIN (device_state jsonb_path_ops) WHERE status = 'active';
```

### Observations (The Hybrid Core)

```sql
-- =============================================================================
-- OBSERVATIONS: Relational skeleton + JSONB for device-specific values
-- This is the key hybrid design decision: common fields are relational columns
-- for fast filtering and aggregation, while observation-specific values live
-- in a structured JSONB column that varies by device type.
-- =============================================================================
CREATE TABLE observations (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Relational foreign keys (always present, always queried)
    patient_id          UUID NOT NULL REFERENCES patients(id),
    patient_device_id   UUID REFERENCES patient_devices(id),
    programme_enrolment_id UUID REFERENCES programme_enrolments(id),

    -- Classification (relational for filtering/grouping)
    observation_type    VARCHAR(50) NOT NULL CHECK (observation_type IN (
                            'blood_pressure', 'heart_rate', 'spo2',
                            'body_weight', 'body_temperature', 'respiratory_rate',
                            'blood_glucose', 'cgm_glucose', 'ecg',
                            'peak_flow', 'spirometry', 'steps', 'sleep',
                            'bmi', 'body_height', 'activity_summary'
                        )),
    loinc_code          VARCHAR(20) NOT NULL,

    -- Primary value (relational for aggregation queries)
    -- For single-value observations, this is the main reading
    -- For multi-value (e.g., BP), this is the "headline" value (systolic)
    primary_value       NUMERIC(10,4),
    primary_unit        VARCHAR(20),                    -- UCUM code

    -- Data quality (relational for filtering)
    data_quality_score  NUMERIC(3,2) CHECK (data_quality_score BETWEEN 0 AND 1),
    data_source         VARCHAR(30) NOT NULL DEFAULT 'device',
    fhir_status         VARCHAR(20) NOT NULL DEFAULT 'final',
    interpretation_code VARCHAR(20),

    -- Timing (relational for range queries and partitioning)
    effective_at        TIMESTAMPTZ NOT NULL,
    received_at         TIMESTAMPTZ NOT NULL DEFAULT now(),

    -- =========================================================================
    -- THE JSONB PAYLOAD: Device-specific observation values
    -- Structure varies by observation_type — this is the flexibility layer
    -- =========================================================================
    observation_values  JSONB NOT NULL,
    /*
        blood_pressure:
        {
            "systolic": 138,
            "diastolic": 88,
            "mean_arterial_pressure": 105,
            "pulse_rate": 72,
            "irregular_heartbeat_detected": false,
            "cuff_size": "medium",
            "body_position": "sitting",
            "measurement_site": "left_arm"
        }

        heart_rate:
        {
            "bpm": 72,
            "measurement_method": "photoplethysmography",
            "regularity": "regular",
            "resting": true
        }

        spo2:
        {
            "spo2_percent": 97,
            "pulse_rate": 68,
            "perfusion_index": 3.2,
            "signal_quality": "good"
        }

        blood_glucose:
        {
            "glucose_mg_dl": 145,
            "glucose_mmol_l": 8.05,
            "meal_context": "post_meal",
            "minutes_since_meal": 120,
            "insulin_dose_prior": 4.0,
            "sample_type": "capillary"
        }

        cgm_glucose:
        {
            "glucose_mg_dl": 142,
            "glucose_mmol_l": 7.88,
            "trend_arrow": "stable",
            "rate_of_change_mg_dl_min": -0.5,
            "sensor_age_hours": 168,
            "is_calibrated": true,
            "predicted_alert": null,
            "time_in_range_24h": {
                "below_54": 0,
                "below_70": 2.1,
                "in_range_70_180": 85.3,
                "above_180": 10.8,
                "above_250": 1.8
            }
        }

        body_weight:
        {
            "weight_kg": 82.5,
            "weight_lbs": 181.9,
            "bmi": 27.3,
            "body_fat_percent": 24.1,
            "lean_mass_kg": 62.6,
            "water_percent": 55.2,
            "impedance_ohm": 520
        }

        ecg:
        {
            "heart_rate_bpm": 68,
            "rhythm_classification": "normal_sinus",
            "pr_interval_ms": 160,
            "qrs_duration_ms": 88,
            "qt_interval_ms": 380,
            "qtc_interval_ms": 405,
            "arrhythmias_detected": [],
            "waveform_reference": "s3://ecg-data/patient-123/2026-05-24T14-30-00.scp",
            "analysis_confidence": 0.95
        }

        spirometry:
        {
            "fev1_liters": 3.2,
            "fvc_liters": 4.1,
            "fev1_fvc_ratio": 0.78,
            "pef_liters_per_min": 480,
            "fev1_predicted_percent": 88,
            "fvc_predicted_percent": 92,
            "quality_grade": "A",
            "maneuver_count": 3,
            "best_maneuver": 2
        }

        sleep:
        {
            "total_sleep_minutes": 420,
            "sleep_efficiency_percent": 87,
            "time_to_sleep_minutes": 12,
            "awakenings_count": 3,
            "stages": {
                "deep_minutes": 95,
                "light_minutes": 210,
                "rem_minutes": 90,
                "awake_minutes": 25
            },
            "sleep_score": 82,
            "resting_heart_rate_avg": 58,
            "spo2_avg": 96,
            "spo2_min": 92,
            "respiratory_rate_avg": 14
        }

        activity_summary:
        {
            "steps": 8432,
            "distance_meters": 6200,
            "calories_burned": 320,
            "active_minutes": 45,
            "sedentary_minutes": 480,
            "floors_climbed": 8,
            "exercise_sessions": [
                { "type": "walking", "duration_minutes": 30, "intensity": "moderate" }
            ]
        }
    */

    -- FHIR mapping reference
    fhir_observation_id VARCHAR(255),

    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
)
PARTITION BY RANGE (effective_at);

-- Create monthly partitions (automated via pg_partman)
CREATE TABLE observations_2026_01 PARTITION OF observations
    FOR VALUES FROM ('2026-01-01') TO ('2026-02-01');
CREATE TABLE observations_2026_02 PARTITION OF observations
    FOR VALUES FROM ('2026-02-01') TO ('2026-03-01');
-- ... etc., managed by pg_partman

-- =============================================================================
-- INDEXES: Hybrid strategy — relational for filtering, GIN for JSONB queries
-- =============================================================================

-- Primary query pattern: patient's readings over time
CREATE INDEX idx_obs_patient_time ON observations(patient_id, effective_at DESC);

-- Filter by type and time
CREATE INDEX idx_obs_type_time ON observations(observation_type, effective_at DESC);

-- Aggregation queries: primary_value for AVG, MIN, MAX
CREATE INDEX idx_obs_primary_value ON observations(patient_id, observation_type, primary_value);

-- Quality filtering
CREATE INDEX idx_obs_low_quality ON observations(data_quality_score)
    WHERE data_quality_score < 0.7;

-- GIN index for JSONB queries (e.g., find all readings with trend_arrow = 'rising_fast')
CREATE INDEX idx_obs_values ON observations USING GIN (observation_values jsonb_path_ops);

-- Partial GIN index for CGM-specific queries (cheaper than indexing all observations)
CREATE INDEX idx_obs_cgm_values ON observations USING GIN (observation_values jsonb_path_ops)
    WHERE observation_type = 'cgm_glucose';

-- Example JSONB queries this enables:
--
-- All CGM readings with rising trend:
--   SELECT * FROM observations
--   WHERE observation_type = 'cgm_glucose'
--     AND observation_values @> '{"trend_arrow": "rising_fast"}'
--     AND effective_at > now() - interval '24 hours';
--
-- Blood pressure readings where irregular heartbeat was detected:
--   SELECT * FROM observations
--   WHERE observation_type = 'blood_pressure'
--     AND observation_values @> '{"irregular_heartbeat_detected": true}'
--     AND patient_id = $1;
--
-- Extract systolic and diastolic for charting:
--   SELECT effective_at,
--          (observation_values->>'systolic')::numeric AS systolic,
--          (observation_values->>'diastolic')::numeric AS diastolic
--   FROM observations
--   WHERE patient_id = $1
--     AND observation_type = 'blood_pressure'
--     AND effective_at BETWEEN $2 AND $3
--   ORDER BY effective_at;
```

### Alert System (Relational + JSONB for Flexible Rule Configuration)

```sql
-- =============================================================================
-- ALERT RULES: JSONB for flexible threshold configuration
-- Different threshold types have different configuration shapes
-- =============================================================================
CREATE TABLE alert_rules (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL REFERENCES organizations(id),
    programme_id        UUID REFERENCES monitoring_programmes(id),
    patient_id          UUID REFERENCES patients(id),
    name                VARCHAR(255) NOT NULL,
    observation_type    VARCHAR(50) NOT NULL,
    severity            VARCHAR(20) NOT NULL DEFAULT 'warning',
    is_active           BOOLEAN NOT NULL DEFAULT true,

    -- Flexible rule configuration in JSONB
    rule_config         JSONB NOT NULL,
    /*
        Static high threshold:
        {
            "type": "static_high",
            "loinc_code": "8480-6",
            "field_path": "systolic",    -- path into observation_values
            "threshold": 180,
            "unit": "mmHg",
            "consecutive_readings": 1
        }

        Static range:
        {
            "type": "static_range",
            "loinc_code": "2339-0",
            "field_path": "glucose_mg_dl",
            "low_threshold": 70,
            "high_threshold": 250,
            "unit": "mg/dL",
            "consecutive_readings": 2,
            "ignore_meal_context": ["pre_meal"]
        }

        Dynamic deviation (AI-assisted):
        {
            "type": "dynamic_deviation",
            "loinc_code": "8480-6",
            "field_path": "systolic",
            "stddev_multiplier": 2.5,
            "baseline_window_days": 14,
            "minimum_samples": 10
        }

        Trend change:
        {
            "type": "trend_change",
            "loinc_code": "29463-7",
            "field_path": "weight_kg",
            "change_threshold": 2.0,
            "change_direction": "increase",
            "window_days": 3,
            "unit": "kg",
            "clinical_context": "CHF weight gain monitoring"
        }

        Missing data:
        {
            "type": "missing_data",
            "expected_interval_hours": 24,
            "grace_period_hours": 6,
            "exclude_weekends": false
        }

        Compound rule (multiple conditions):
        {
            "type": "compound",
            "operator": "AND",
            "conditions": [
                {
                    "observation_type": "blood_pressure",
                    "field_path": "systolic",
                    "operator": ">",
                    "threshold": 160
                },
                {
                    "observation_type": "heart_rate",
                    "field_path": "bpm",
                    "operator": ">",
                    "threshold": 100
                }
            ]
        }
    */

    -- Alert behaviour configuration
    behaviour_config    JSONB NOT NULL DEFAULT '{}',
    /*
        {
            "cooldown_minutes": 60,
            "requires_acknowledgement": true,
            "auto_escalation_minutes": 120,
            "escalation_provider_id": "uuid-here",
            "notification_channels": ["push", "sms"],
            "suppress_during_quiet_hours": true,
            "max_alerts_per_day": 5
        }
    */

    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_alert_rules_active ON alert_rules(organization_id, observation_type)
    WHERE is_active = true;
CREATE INDEX idx_alert_rules_patient ON alert_rules(patient_id)
    WHERE patient_id IS NOT NULL AND is_active = true;

-- =============================================================================
-- ALERTS: Generated alerts with JSONB for context
-- =============================================================================
CREATE TABLE alerts (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    alert_rule_id       UUID REFERENCES alert_rules(id),
    patient_id          UUID NOT NULL REFERENCES patients(id),
    observation_id      UUID REFERENCES observations(id),
    severity            VARCHAR(20) NOT NULL,
    status              VARCHAR(20) NOT NULL DEFAULT 'active',
    triggered_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    acknowledged_at     TIMESTAMPTZ,
    acknowledged_by     UUID REFERENCES providers(id),
    resolved_at         TIMESTAMPTZ,
    resolved_by         UUID REFERENCES providers(id),

    -- Alert context in JSONB (varies by rule type)
    alert_context       JSONB NOT NULL,
    /*
        {
            "title": "Systolic BP > 180 mmHg",
            "description": "Patient's systolic blood pressure reading of 192 mmHg exceeds threshold of 180 mmHg",
            "trigger_value": 192,
            "trigger_unit": "mmHg",
            "threshold_value": 180,
            "observation_values": { "systolic": 192, "diastolic": 98, "pulse_rate": 88 },
            "patient_baseline": { "mean": 135, "stddev": 12 },
            "recent_trend": [
                { "at": "2026-05-24T08:00:00Z", "value": 142 },
                { "at": "2026-05-24T14:00:00Z", "value": 155 },
                { "at": "2026-05-24T20:00:00Z", "value": 192 }
            ],
            "ai_triage": {
                "risk_score": 0.82,
                "recommendation": "Immediate follow-up recommended. Rising trend over 12 hours with current reading significantly above baseline.",
                "contributing_factors": ["upward_trend", "above_2_stddev", "elevated_pulse"]
            },
            "resolution_notes": null,
            "marked_false_positive": false
        }
    */

    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_alerts_patient_active ON alerts(patient_id, severity DESC, triggered_at DESC)
    WHERE status IN ('active', 'escalated');
CREATE INDEX idx_alerts_org ON alerts(
    (alert_context->>'organization_id'),
    triggered_at DESC
) WHERE status IN ('active', 'escalated');
```

### AI and Predictions (JSONB-Heavy)

```sql
-- =============================================================================
-- PATIENT BASELINES: AI-computed baselines with JSONB for model-specific data
-- =============================================================================
CREATE TABLE patient_baselines (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    patient_id          UUID NOT NULL REFERENCES patients(id),
    observation_type    VARCHAR(50) NOT NULL,
    loinc_code          VARCHAR(20) NOT NULL,
    computed_at         TIMESTAMPTZ NOT NULL DEFAULT now(),

    -- Core statistics (relational for comparison queries)
    baseline_mean       NUMERIC(10,4) NOT NULL,
    baseline_stddev     NUMERIC(10,4) NOT NULL,
    sample_count        INT NOT NULL,

    -- Full statistical profile in JSONB
    statistics          JSONB NOT NULL,
    /*
        {
            "median": 132.5,
            "p5": 118.0,
            "p25": 126.0,
            "p75": 140.0,
            "p95": 158.0,
            "iqr": 14.0,
            "skewness": 0.35,
            "kurtosis": 2.8,
            "window_start": "2026-04-24",
            "window_end": "2026-05-24",
            "time_of_day_patterns": {
                "morning_mean": 138.2,
                "afternoon_mean": 132.1,
                "evening_mean": 130.5
            },
            "day_of_week_patterns": {
                "weekday_mean": 134.5,
                "weekend_mean": 130.2
            },
            "trend": {
                "direction": "stable",
                "slope_per_day": -0.1,
                "r_squared": 0.05
            },
            "model_version": "baseline-v2.3",
            "confidence_score": 0.92
        }
    */

    UNIQUE (patient_id, observation_type, computed_at)
);

-- =============================================================================
-- DETERIORATION PREDICTIONS: ML predictions with JSONB for model outputs
-- =============================================================================
CREATE TABLE deterioration_predictions (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    patient_id          UUID NOT NULL REFERENCES patients(id),
    prediction_type     VARCHAR(50) NOT NULL,
    probability         NUMERIC(5,4) NOT NULL,
    predicted_at        TIMESTAMPTZ NOT NULL DEFAULT now(),

    -- Full prediction context in JSONB
    prediction_detail   JSONB NOT NULL,
    /*
        {
            "model_name": "deterioration-v3.1",
            "model_version": "3.1.2",
            "horizon_hours": 48,
            "features_used": {
                "bp_trend_3d": "rising",
                "weight_change_3d_kg": 1.8,
                "hr_variability_24h": "decreased",
                "spo2_min_24h": 93,
                "reading_adherence_7d": 0.85
            },
            "contributing_factors": [
                { "factor": "weight_gain_3d", "importance": 0.35, "value": 1.8 },
                { "factor": "bp_trend_rising", "importance": 0.28, "value": "3_day_increase" },
                { "factor": "spo2_dipping", "importance": 0.22, "value": 93 }
            ],
            "explanation": "Weight gain of 1.8 kg over 3 days combined with rising blood pressure and overnight SpO2 dips suggests possible fluid retention consistent with CHF exacerbation.",
            "similar_patients_outcome_rate": 0.34,
            "recommended_actions": [
                "Contact patient to assess symptoms",
                "Review current diuretic dose",
                "Consider scheduling telehealth visit"
            ],
            "outcome": {
                "verified": null,
                "actual": null,
                "verified_at": null
            }
        }
    */

    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_predictions_patient ON deterioration_predictions(patient_id, predicted_at DESC);
CREATE INDEX idx_predictions_high_risk ON deterioration_predictions(probability DESC, predicted_at DESC)
    WHERE probability > 0.5;
```

### Billing (Relational — Precision Required)

```sql
-- =============================================================================
-- MONITORING PROGRAMMES: Relational (small, stable table)
-- =============================================================================
CREATE TABLE monitoring_programmes (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL REFERENCES organizations(id),
    name                VARCHAR(255) NOT NULL,
    type                VARCHAR(10) NOT NULL CHECK (type IN ('RPM', 'CCM', 'RTM', 'PCM', 'TCM')),
    is_active           BOOLEAN NOT NULL DEFAULT true,

    -- Programme-specific configuration
    config              JSONB NOT NULL DEFAULT '{}',
    /*
        {
            "required_reading_days": 16,
            "default_alert_rules": [ "uuid-1", "uuid-2" ],
            "care_plan_templates": [ "CHF", "Diabetes Type 2", "Hypertension" ],
            "eligible_icd10_codes": [ "I10", "I50.*", "E11.*", "E13.*" ],
            "billing_rates": {
                "99453": 19.32,
                "99454": 55.72,
                "99457": 50.18,
                "99458": 41.42
            }
        }
    */

    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- =============================================================================
-- PROGRAMME ENROLMENTS: Relational
-- =============================================================================
CREATE TABLE programme_enrolments (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    patient_id          UUID NOT NULL REFERENCES patients(id),
    programme_id        UUID NOT NULL REFERENCES monitoring_programmes(id),
    enrolled_date       DATE NOT NULL,
    disenrolled_date    DATE,
    status              VARCHAR(20) NOT NULL DEFAULT 'active',
    setup_completed     BOOLEAN NOT NULL DEFAULT false,
    setup_completed_date DATE,
    billing_eligible    BOOLEAN NOT NULL DEFAULT true,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (patient_id, programme_id, enrolled_date)
);

-- =============================================================================
-- BILLING PERIODS: Relational with generated columns for CPT eligibility
-- Billing accuracy is critical — no JSONB shortcuts here
-- =============================================================================
CREATE TABLE billing_periods (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    programme_enrolment_id UUID NOT NULL REFERENCES programme_enrolments(id),
    patient_id          UUID NOT NULL REFERENCES patients(id),
    period_start        DATE NOT NULL,
    period_end          DATE NOT NULL,

    transmission_day_count INT NOT NULL DEFAULT 0,
    is_99454_eligible   BOOLEAN GENERATED ALWAYS AS (transmission_day_count >= 16) STORED,

    clinical_time_minutes INT NOT NULL DEFAULT 0,
    interactive_time_minutes INT NOT NULL DEFAULT 0,
    is_99457_eligible   BOOLEAN GENERATED ALWAYS AS (clinical_time_minutes >= 20) STORED,
    additional_time_increments INT GENERATED ALWAYS AS (
        GREATEST(0, (clinical_time_minutes - 20) / 20)
    ) STORED,

    setup_billed        BOOLEAN NOT NULL DEFAULT false,

    billing_status      VARCHAR(20) NOT NULL DEFAULT 'tracking',
    billing_provider_id UUID REFERENCES providers(id),

    -- Claim details in JSONB (varies by clearinghouse)
    claim_details       JSONB NOT NULL DEFAULT '{}',
    /*
        {
            "claim_id": "CLM-2026-05-001234",
            "submitted_at": "2026-06-01T10:00:00Z",
            "cpt_codes_billed": ["99454", "99457", "99458"],
            "icd10_codes": ["I10", "E11.65"],
            "place_of_service": "11",
            "billing_npi": "1234567890",
            "supervising_npi": "0987654321",
            "paid_at": "2026-06-15T00:00:00Z",
            "paid_amount": 147.32,
            "adjustments": [
                { "code": "CO-45", "amount": -5.50, "reason": "Contractual adjustment" }
            ],
            "denial_reason": null,
            "remittance_advice": "ERA-20260615-5678"
        }
    */

    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (programme_enrolment_id, period_start)
);

-- =============================================================================
-- CLINICAL TIME ENTRIES: Relational for billing accuracy
-- =============================================================================
CREATE TABLE clinical_time_entries (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    billing_period_id   UUID NOT NULL REFERENCES billing_periods(id),
    provider_id         UUID NOT NULL REFERENCES providers(id),
    patient_id          UUID NOT NULL REFERENCES patients(id),
    activity_type       VARCHAR(50) NOT NULL,
    duration_minutes    INT NOT NULL CHECK (duration_minutes > 0),
    is_interactive      BOOLEAN NOT NULL DEFAULT false,
    started_at          TIMESTAMPTZ NOT NULL,
    ended_at            TIMESTAMPTZ NOT NULL,
    em_service_on_date  BOOLEAN NOT NULL DEFAULT false,
    is_billable         BOOLEAN GENERATED ALWAYS AS (
        NOT em_service_on_date AND duration_minutes > 0
    ) STORED,

    -- Notes as JSONB
    entry_details       JSONB NOT NULL DEFAULT '{}',
    /*
        {
            "description": "Reviewed BP trend, called patient to discuss medication adjustment",
            "communication_method": "phone",
            "call_duration_seconds": 480,
            "topics_discussed": ["blood_pressure_trend", "medication_review"],
            "outcome": "Patient agreed to take evening dose earlier",
            "follow_up_needed": true,
            "follow_up_date": "2026-05-31"
        }
    */

    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_clinical_time_billing ON clinical_time_entries(billing_period_id);

-- =============================================================================
-- TRANSMISSION DAYS: Relational
-- =============================================================================
CREATE TABLE transmission_days (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    billing_period_id   UUID NOT NULL REFERENCES billing_periods(id),
    patient_id          UUID NOT NULL REFERENCES patients(id),
    transmission_date   DATE NOT NULL,
    observation_count   INT NOT NULL DEFAULT 0,
    device_types_used   TEXT[],
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (billing_period_id, transmission_date)
);
```

### Care Plans, Tasks, and Communication

```sql
-- =============================================================================
-- CARE PLANS: Relational core + JSONB for plan details
-- =============================================================================
CREATE TABLE care_plans (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    patient_id          UUID NOT NULL REFERENCES patients(id),
    programme_enrolment_id UUID REFERENCES programme_enrolments(id),
    template_name       VARCHAR(255),
    title               VARCHAR(500) NOT NULL,
    status              VARCHAR(20) NOT NULL DEFAULT 'active',
    start_date          DATE NOT NULL,
    end_date            DATE,
    review_date         DATE,
    created_by          UUID REFERENCES providers(id),
    fhir_careplan_id    VARCHAR(255),

    -- Care plan details in JSONB
    plan_details        JSONB NOT NULL DEFAULT '{}',
    /*
        {
            "description": "Comprehensive CHF management plan",
            "goals": [
                {
                    "id": "goal-1",
                    "description": "Maintain systolic BP below 140 mmHg",
                    "observation_type": "blood_pressure",
                    "target": { "field": "systolic", "operator": "<", "value": 140, "unit": "mmHg" },
                    "status": "in_progress",
                    "due_date": "2026-08-24"
                },
                {
                    "id": "goal-2",
                    "description": "Weight stable within 2 kg of baseline",
                    "observation_type": "body_weight",
                    "target": { "field": "weight_kg", "operator": "range", "low": 80, "high": 84, "unit": "kg" },
                    "status": "in_progress"
                }
            ],
            "interventions": [
                "Daily blood pressure monitoring (morning and evening)",
                "Daily weight monitoring (morning, before breakfast)",
                "Fluid restriction: 1.5L per day",
                "Low-sodium diet education"
            ],
            "medications_to_monitor": [
                { "name": "Lisinopril", "dose": "20mg", "frequency": "daily" },
                { "name": "Furosemide", "dose": "40mg", "frequency": "daily" }
            ],
            "escalation_criteria": [
                "Weight gain > 2 kg in 3 days",
                "Systolic BP > 180 or < 90 mmHg",
                "SpO2 < 92%"
            ]
        }
    */

    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- =============================================================================
-- TASKS: Relational core + JSONB for details
-- =============================================================================
CREATE TABLE tasks (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    patient_id          UUID NOT NULL REFERENCES patients(id),
    alert_id            UUID REFERENCES alerts(id),
    care_plan_id        UUID REFERENCES care_plans(id),
    assigned_to         UUID REFERENCES providers(id),
    assigned_by         UUID REFERENCES providers(id),
    title               VARCHAR(500) NOT NULL,
    task_type           VARCHAR(30) NOT NULL,
    priority            VARCHAR(10) NOT NULL DEFAULT 'normal',
    status              VARCHAR(20) NOT NULL DEFAULT 'pending',
    due_at              TIMESTAMPTZ,
    completed_at        TIMESTAMPTZ,
    completed_by        UUID REFERENCES providers(id),

    task_details        JSONB NOT NULL DEFAULT '{}',

    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_tasks_assigned ON tasks(assigned_to, status, due_at);

-- =============================================================================
-- AUDIT LOG: Relational with JSONB for change details
-- =============================================================================
CREATE TABLE audit_log (
    id                  BIGSERIAL PRIMARY KEY,
    event_time          TIMESTAMPTZ NOT NULL DEFAULT now(),
    user_id             UUID,
    user_type           VARCHAR(20) NOT NULL,
    patient_id          UUID,
    action              VARCHAR(20) NOT NULL,
    resource_type       VARCHAR(50) NOT NULL,
    resource_id         UUID,
    ip_address          INET,

    -- Change details in JSONB (flexible for any resource type)
    change_details      JSONB NOT NULL DEFAULT '{}',
    /*
        {
            "description": "Updated patient contact information",
            "old_values": { "phone_primary": "555-0100" },
            "new_values": { "phone_primary": "555-0200" },
            "user_agent": "Mozilla/5.0 ...",
            "session_id": "sess-abc-123"
        }
    */

    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
)
PARTITION BY RANGE (event_time);

CREATE INDEX idx_audit_patient ON audit_log(patient_id, event_time DESC);
CREATE INDEX idx_audit_user ON audit_log(user_id, event_time DESC);
```

---

## Pros

1. **Single database, dual personality**: All data lives in one PostgreSQL instance. No need to manage a separate document database, no data synchronization between systems, no polyglot persistence operational burden. This dramatically reduces infrastructure complexity while still providing document-style flexibility where needed.

2. **Schema flexibility where it matters most**: The observation_values JSONB column eliminates the "wide table" problem entirely. Adding support for a new device type (e.g., a continuous respiratory rate patch) requires no schema migration — just a new observation_type value and a new JSONB structure. The application layer validates the JSONB shape per observation_type using JSON Schema.

3. **Relational integrity where it matters most**: Billing tables use generated columns and strict relational constraints. Patient-provider relationships use foreign keys. No amount of JSONB flexibility is worth a billing error or an orphaned observation. The model draws a clear line: use JSONB for variable data shapes, use relational columns for data that must be consistent and queryable.

4. **Full SQL compatibility**: Unlike a pure document database, you can still JOIN observations to patients, GROUP BY observation_type, compute aggregates with window functions, and use all of PostgreSQL's analytical capabilities. JSONB extraction operators (->> for text, -> for JSON objects) integrate seamlessly into SQL queries.

5. **GIN-indexed JSONB queries**: The @> containment operator with GIN indexes enables fast queries into JSONB columns without full table scans. "Find all blood pressure readings where irregular heartbeat was detected" is a single indexed query, not an application-level filter.

6. **Natural FHIR mapping**: FHIR resources are inherently JSON documents. Storing observation values as JSONB makes the FHIR export path straightforward — the observation_values column is already close to the FHIR Observation.value structure. Import from FHIR servers can store the original FHIR JSON alongside the extracted relational fields.

7. **Gradual schema evolution**: New fields can be added to JSONB structures without migration. Old records simply lack the new field (null by default). Application code handles both old and new shapes. This is particularly valuable during rapid early development when the data model is still being discovered.

8. **Reduced ORM friction**: Modern ORMs (Prisma, SQLAlchemy, TypeORM, Drizzle) have excellent JSONB support. Developers can work with typed objects that map to JSONB columns without the impedance mismatch of mapping object hierarchies to normalized tables.

---

## Cons

1. **No referential integrity within JSONB**: The diagnoses array in the patients table has no foreign key validation. A care plan goal referencing an observation_type in JSONB cannot be validated by the database. Application-level validation must compensate, which is less reliable than database constraints.

2. **JSONB schema drift risk**: Without database-enforced schemas, different application versions may write different JSONB shapes to the same column. Over time, the "schema" of a JSONB column becomes the union of all shapes ever written. JSON Schema validation in the application layer helps but is not enforced at the database level (PostgreSQL has no native JSON Schema CHECK constraint).

3. **JSONB indexing trade-offs**: GIN indexes on JSONB columns are larger than B-tree indexes on typed columns and are more expensive to maintain on writes. For high-volume tables like observations (millions of rows per month), the GIN index maintenance cost is significant. Partial GIN indexes (filtered by observation_type) mitigate this but add operational complexity.

4. **Complex JSONB queries are slower**: While simple containment queries (@>) are fast with GIN indexes, complex JSONB queries involving nested path navigation, range comparisons on numeric values within JSON, or cross-key conditions may not use indexes effectively and fall back to sequential scans. "Find all CGM readings where glucose is above 250 AND rate of change exceeds 3 mg/dL/min" requires careful query planning.

5. **Reporting complexity**: Business intelligence tools and reporting engines generally work better with flat relational columns than with JSONB extraction expressions. Building reports against JSONB data requires either materializing views that flatten the JSON or teaching report writers to use PostgreSQL JSON operators.

6. **Backup size**: JSONB stores field names in every row (unlike relational columns where names are metadata). The observation_values column stores "systolic", "diastolic", "mean_arterial_pressure" as strings in every blood pressure reading. PostgreSQL's TOAST compression helps, but JSONB tables are still larger than equivalent normalized tables.

7. **Partial update inefficiency**: Updating a single field in a JSONB column requires rewriting the entire JSONB value. For large JSONB documents (e.g., care plan details), frequent partial updates are less efficient than updating a single relational column. PostgreSQL's jsonb_set() function helps at the application level, but the storage engine still writes a full new row version.

---

## Migration and Scaling Considerations

### JSONB Schema Validation Strategy

Since PostgreSQL does not enforce JSONB schemas natively, validation must happen at the application layer:

```python
# JSON Schema validation for observation values
OBSERVATION_SCHEMAS = {
    "blood_pressure": {
        "type": "object",
        "required": ["systolic", "diastolic"],
        "properties": {
            "systolic": {"type": "number", "minimum": 40, "maximum": 300},
            "diastolic": {"type": "number", "minimum": 20, "maximum": 200},
            "mean_arterial_pressure": {"type": "number"},
            "pulse_rate": {"type": "number", "minimum": 20, "maximum": 250},
            "irregular_heartbeat_detected": {"type": "boolean"},
            "body_position": {"enum": ["sitting", "standing", "supine", "reclining"]},
            "measurement_site": {"enum": ["left_arm", "right_arm", "left_wrist", "right_wrist"]}
        }
    },
    "cgm_glucose": {
        "type": "object",
        "required": ["glucose_mg_dl"],
        "properties": {
            "glucose_mg_dl": {"type": "number", "minimum": 20, "maximum": 600},
            "trend_arrow": {"enum": ["rising_fast", "rising", "stable", "falling", "falling_fast"]},
            "rate_of_change_mg_dl_min": {"type": "number"},
            "sensor_age_hours": {"type": "number"},
            "is_calibrated": {"type": "boolean"}
        }
    }
    # ... schemas for each observation type
}
```

### Materialized Views for Reporting

```sql
-- Flatten JSONB for BI tools and dashboards
CREATE MATERIALIZED VIEW mv_bp_readings AS
SELECT
    o.id,
    o.patient_id,
    p.mrn,
    p.first_name || ' ' || p.last_name AS patient_name,
    o.effective_at,
    (o.observation_values->>'systolic')::numeric AS systolic,
    (o.observation_values->>'diastolic')::numeric AS diastolic,
    (o.observation_values->>'mean_arterial_pressure')::numeric AS map,
    (o.observation_values->>'pulse_rate')::numeric AS pulse_rate,
    (o.observation_values->>'irregular_heartbeat_detected')::boolean AS irregular_heartbeat,
    o.data_quality_score,
    o.interpretation_code
FROM observations o
JOIN patients p ON p.id = o.patient_id
WHERE o.observation_type = 'blood_pressure'
  AND o.effective_at > now() - interval '90 days';

CREATE INDEX idx_mv_bp_patient ON mv_bp_readings(patient_id, effective_at DESC);

-- Refresh strategy: every 5 minutes for clinical dashboards
-- Use pg_cron: SELECT cron.schedule('refresh_bp_mv', '*/5 * * * *',
--   'REFRESH MATERIALIZED VIEW CONCURRENTLY mv_bp_readings');
```

### Scaling Path

| Scale | Strategy |
|-------|----------|
| < 10,000 patients | Single PostgreSQL, 32 GB RAM, NVMe SSD |
| 10,000 - 50,000 | Add read replica, partition observations, materialized views for dashboards |
| 50,000 - 200,000 | Multiple read replicas, pg_partman automation, consider TimescaleDB extension for observations |
| > 200,000 | Citus for horizontal sharding by organization_id, dedicated analytics replica |

### Migrating from Pure Relational (Suggestion 1)

If starting with the normalized model and migrating to hybrid:

1. Add JSONB columns to existing tables (non-breaking)
2. Backfill JSONB from relational columns using UPDATE queries
3. Update application code to read from JSONB
4. Deprecate redundant relational columns (do not drop — mark as unused)
5. New device types use JSONB only (no new relational columns)

### Migrating to Document Database (if needed)

The JSONB columns serve as a stepping stone. If the platform outgrows PostgreSQL's document capabilities:

1. JSONB columns already contain well-structured JSON documents
2. Export to MongoDB or CouchDB is a straightforward JSON dump
3. The relational core (patients, billing, care teams) stays in PostgreSQL
4. Only the high-volume document data (observations, predictions) moves

### Technology Recommendations

| Concern | Recommendation |
|---------|---------------|
| Database | PostgreSQL 16+ with JSONB, GIN indexes |
| JSONB Validation | Application-level JSON Schema validation (ajv, jsonschema) |
| Partitioning | pg_partman for observations table, monthly partitions |
| Materialized Views | pg_cron for scheduled refresh of reporting views |
| Encryption | pgcrypto for PHI columns, volume encryption for defense in depth |
| Audit | pgAudit + trigger-based change capture to audit_log |
| Backup | pgBackRest with continuous WAL archiving |
| ORM | Prisma (TypeScript), SQLAlchemy (Python), or Drizzle (TypeScript) |
| Monitoring | pg_stat_statements, auto_explain for slow JSONB queries |

This model is the recommended starting point for most teams. It provides the relational guarantees needed for billing and clinical safety while accommodating the inherent variability of medical device data. It avoids the operational complexity of polyglot persistence and event sourcing while remaining flexible enough to support new device types without schema migrations. The single-database architecture also simplifies HIPAA compliance — one database to encrypt, audit, back up, and secure.
