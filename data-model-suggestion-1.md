# Data Model Suggestion 1: Normalized Relational Database (PostgreSQL)

## Overview

This model uses a fully normalized relational schema in PostgreSQL, designed to enforce referential integrity, support complex clinical queries, and provide a solid foundation for HIPAA-compliant audit trails. Every entity — patients, devices, observations, alerts, care plans, billing records — occupies its own table with explicit foreign key relationships and typed columns. The design follows Third Normal Form (3NF) with targeted denormalization only where query performance demands it.

This approach aligns with the traditional healthcare IT pattern where data consistency and auditability take precedence over write throughput. It maps cleanly to FHIR R4 resource types (Patient, Device, Observation, Encounter, CareTeam, CarePlan) while maintaining the relational discipline needed for billing accuracy and regulatory reporting.

---

## Technology Stack

| Component | Technology | Rationale |
|-----------|-----------|-----------|
| Primary Database | PostgreSQL 16+ | HIPAA-friendly, pgcrypto for column-level encryption, pgAudit for audit logging, row-level security, mature ecosystem |
| Encryption at Rest | pgcrypto + OS/cloud volume encryption | AES-256 for PHI columns, volume-level for defense in depth |
| Audit Logging | pgAudit extension | Captures reads, writes, DDL linked to authenticated identities |
| Connection Pooling | PgBouncer | Required for high-concurrency care team dashboards |
| Migrations | Flyway or Liquibase | Versioned, repeatable schema migrations |
| Monitoring | pg_stat_statements + Prometheus | Query performance tracking |

---

## Complete Schema Definition

### Core Identity and Organization

```sql
-- =============================================================================
-- ORGANIZATIONS: Health systems, practices, home health agencies
-- =============================================================================
CREATE TABLE organizations (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name                VARCHAR(255) NOT NULL,
    type                VARCHAR(50) NOT NULL CHECK (type IN (
                            'health_system', 'physician_practice',
                            'home_health_agency', 'clinic', 'hospital'
                        )),
    npi                 VARCHAR(10) UNIQUE,          -- National Provider Identifier
    tax_id              VARCHAR(20),
    address_line1       VARCHAR(255),
    address_line2       VARCHAR(255),
    city                VARCHAR(100),
    state               VARCHAR(2),
    zip_code            VARCHAR(10),
    phone               VARCHAR(20),
    fhir_endpoint_url   VARCHAR(500),                -- Organization's FHIR server
    ehr_system          VARCHAR(50),                 -- 'epic', 'cerner', 'meditech', etc.
    timezone            VARCHAR(50) NOT NULL DEFAULT 'America/New_York',
    is_active           BOOLEAN NOT NULL DEFAULT true,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- =============================================================================
-- PATIENTS: Core demographics, linked to FHIR Patient resource
-- =============================================================================
CREATE TABLE patients (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL REFERENCES organizations(id),
    mrn                 VARCHAR(50) NOT NULL,         -- Medical Record Number
    fhir_patient_id     VARCHAR(255),                 -- ID in external FHIR server
    first_name          VARCHAR(100) NOT NULL,
    last_name           VARCHAR(100) NOT NULL,
    date_of_birth       DATE NOT NULL,
    gender              VARCHAR(20) NOT NULL CHECK (gender IN (
                            'male', 'female', 'other', 'unknown'
                        )),
    -- Encrypted PHI fields using pgcrypto
    ssn_encrypted       BYTEA,                        -- pgcrypto AES-256
    email               VARCHAR(255),
    phone_primary       VARCHAR(20),
    phone_secondary     VARCHAR(20),
    address_line1       VARCHAR(255),
    address_line2       VARCHAR(255),
    city                VARCHAR(100),
    state               VARCHAR(2),
    zip_code            VARCHAR(10),
    preferred_language  VARCHAR(10) DEFAULT 'en',
    emergency_contact_name   VARCHAR(200),
    emergency_contact_phone  VARCHAR(20),
    enrollment_date     DATE NOT NULL,
    disenrollment_date  DATE,
    status              VARCHAR(20) NOT NULL DEFAULT 'active' CHECK (status IN (
                            'active', 'paused', 'disenrolled', 'deceased'
                        )),
    risk_score          NUMERIC(5,2),                 -- AI-computed risk stratification
    risk_tier           VARCHAR(20) CHECK (risk_tier IN (
                            'low', 'moderate', 'high', 'critical'
                        )),
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organization_id, mrn)
);

CREATE INDEX idx_patients_org_status ON patients(organization_id, status);
CREATE INDEX idx_patients_risk_tier ON patients(risk_tier) WHERE status = 'active';
CREATE INDEX idx_patients_fhir_id ON patients(fhir_patient_id) WHERE fhir_patient_id IS NOT NULL;

-- =============================================================================
-- PATIENT DIAGNOSES: ICD-10 codes for conditions being monitored
-- =============================================================================
CREATE TABLE patient_diagnoses (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    patient_id          UUID NOT NULL REFERENCES patients(id),
    icd10_code          VARCHAR(10) NOT NULL,         -- e.g., 'I10' for hypertension
    description         VARCHAR(500) NOT NULL,
    is_primary          BOOLEAN NOT NULL DEFAULT false,
    diagnosed_date      DATE,
    resolved_date       DATE,
    status              VARCHAR(20) NOT NULL DEFAULT 'active' CHECK (status IN (
                            'active', 'resolved', 'inactive'
                        )),
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_patient_diagnoses_patient ON patient_diagnoses(patient_id, status);
```

### Care Teams and Providers

```sql
-- =============================================================================
-- PROVIDERS: Clinicians, nurses, care coordinators
-- =============================================================================
CREATE TABLE providers (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL REFERENCES organizations(id),
    npi                 VARCHAR(10) UNIQUE,
    first_name          VARCHAR(100) NOT NULL,
    last_name           VARCHAR(100) NOT NULL,
    email               VARCHAR(255) NOT NULL,
    phone               VARCHAR(20),
    role                VARCHAR(50) NOT NULL CHECK (role IN (
                            'physician', 'nurse_practitioner', 'registered_nurse',
                            'licensed_practical_nurse', 'care_coordinator',
                            'medical_assistant', 'pharmacist', 'dietitian',
                            'social_worker', 'administrator'
                        )),
    specialty           VARCHAR(100),
    license_number      VARCHAR(50),
    license_state       VARCHAR(2),
    is_billing_provider BOOLEAN NOT NULL DEFAULT false,
    fhir_practitioner_id VARCHAR(255),
    is_active           BOOLEAN NOT NULL DEFAULT true,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- =============================================================================
-- CARE TEAMS: Maps providers to patients with roles
-- =============================================================================
CREATE TABLE care_teams (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    patient_id          UUID NOT NULL REFERENCES patients(id),
    name                VARCHAR(255),
    status              VARCHAR(20) NOT NULL DEFAULT 'active',
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE care_team_members (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    care_team_id        UUID NOT NULL REFERENCES care_teams(id),
    provider_id         UUID NOT NULL REFERENCES providers(id),
    role                VARCHAR(50) NOT NULL CHECK (role IN (
                            'lead_physician', 'attending_physician', 'primary_nurse',
                            'care_coordinator', 'specialist', 'support'
                        )),
    is_primary          BOOLEAN NOT NULL DEFAULT false,
    start_date          DATE NOT NULL DEFAULT CURRENT_DATE,
    end_date            DATE,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (care_team_id, provider_id)
);

CREATE INDEX idx_care_team_members_provider ON care_team_members(provider_id);
```

### Monitoring Programmes and Enrolment

```sql
-- =============================================================================
-- MONITORING PROGRAMMES: RPM, CCM, RTM, PCM, TCM configurations
-- =============================================================================
CREATE TABLE monitoring_programmes (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL REFERENCES organizations(id),
    name                VARCHAR(255) NOT NULL,
    type                VARCHAR(10) NOT NULL CHECK (type IN (
                            'RPM', 'CCM', 'RTM', 'PCM', 'TCM'
                        )),
    description         TEXT,
    required_reading_days_per_month  INT NOT NULL DEFAULT 16,  -- CMS requirement
    is_active           BOOLEAN NOT NULL DEFAULT true,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- =============================================================================
-- PROGRAMME ENROLMENTS: Patient enrolment in specific programmes
-- =============================================================================
CREATE TABLE programme_enrolments (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    patient_id          UUID NOT NULL REFERENCES patients(id),
    programme_id        UUID NOT NULL REFERENCES monitoring_programmes(id),
    enrolled_date       DATE NOT NULL,
    disenrolled_date    DATE,
    status              VARCHAR(20) NOT NULL DEFAULT 'active' CHECK (status IN (
                            'active', 'paused', 'completed', 'disenrolled'
                        )),
    billing_eligible    BOOLEAN NOT NULL DEFAULT true,
    setup_completed     BOOLEAN NOT NULL DEFAULT false,  -- For CPT 99453
    setup_completed_date DATE,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (patient_id, programme_id, enrolled_date)
);

CREATE INDEX idx_programme_enrolments_active ON programme_enrolments(patient_id)
    WHERE status = 'active';
```

### Devices and Pairing

```sql
-- =============================================================================
-- DEVICE TYPES: Catalogue of supported device categories
-- =============================================================================
CREATE TABLE device_types (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name                VARCHAR(100) NOT NULL,
    category            VARCHAR(50) NOT NULL CHECK (category IN (
                            'blood_pressure_cuff', 'pulse_oximeter', 'weight_scale',
                            'glucose_monitor', 'cgm', 'ecg_patch', 'thermometer',
                            'activity_tracker', 'spirometer', 'peak_flow_meter'
                        )),
    manufacturer        VARCHAR(100),
    model               VARCHAR(100),
    connectivity        VARCHAR(20) NOT NULL CHECK (connectivity IN (
                            'bluetooth', 'cellular', 'wifi', 'usb', 'manual_entry'
                        )),
    ieee_11073_profile  VARCHAR(50),                  -- IEEE 11073-104xx specialization
    fda_clearance_number VARCHAR(50),
    supported_observations TEXT[],                     -- LOINC codes this device produces
    is_active           BOOLEAN NOT NULL DEFAULT true,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- =============================================================================
-- PATIENT DEVICES: Device assignments to patients
-- =============================================================================
CREATE TABLE patient_devices (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    patient_id          UUID NOT NULL REFERENCES patients(id),
    device_type_id      UUID NOT NULL REFERENCES device_types(id),
    serial_number       VARCHAR(100),
    mac_address         VARCHAR(17),                  -- Bluetooth MAC
    firmware_version    VARCHAR(50),
    assigned_date       DATE NOT NULL,
    returned_date       DATE,
    status              VARCHAR(20) NOT NULL DEFAULT 'active' CHECK (status IN (
                            'active', 'inactive', 'returned', 'lost', 'malfunctioning'
                        )),
    last_sync_at        TIMESTAMPTZ,
    battery_level       SMALLINT CHECK (battery_level BETWEEN 0 AND 100),
    fhir_device_id      VARCHAR(255),
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_patient_devices_patient ON patient_devices(patient_id, status);
CREATE INDEX idx_patient_devices_sync ON patient_devices(last_sync_at)
    WHERE status = 'active';
```

### Clinical Observations (Vital Signs)

```sql
-- =============================================================================
-- OBSERVATIONS: The heart of RPM — all biometric readings
-- Each row maps to a FHIR Observation resource
-- =============================================================================
CREATE TABLE observations (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    patient_id          UUID NOT NULL REFERENCES patients(id),
    patient_device_id   UUID REFERENCES patient_devices(id),
    programme_enrolment_id UUID REFERENCES programme_enrolments(id),

    -- FHIR/LOINC coding
    loinc_code          VARCHAR(20) NOT NULL,          -- e.g., '85354-9' for BP panel
    observation_type    VARCHAR(50) NOT NULL CHECK (observation_type IN (
                            'blood_pressure', 'heart_rate', 'spo2',
                            'body_weight', 'body_temperature', 'respiratory_rate',
                            'blood_glucose', 'cgm_glucose', 'ecg',
                            'peak_flow', 'spirometry', 'steps', 'sleep',
                            'bmi', 'body_height'
                        )),

    -- Value storage — single-value observations
    value_numeric       NUMERIC(10,4),
    value_unit          VARCHAR(20),                   -- UCUM unit code
    value_string        VARCHAR(500),                  -- For non-numeric observations

    -- Blood pressure uses components (systolic + diastolic)
    systolic_value      NUMERIC(6,2),                  -- mmHg, LOINC 8480-6
    diastolic_value     NUMERIC(6,2),                  -- mmHg, LOINC 8462-4
    mean_arterial_pressure NUMERIC(6,2),               -- Derived

    -- CGM-specific fields
    cgm_trend_arrow     VARCHAR(20),                   -- 'rising_fast', 'rising', 'stable', etc.

    -- Data quality
    data_quality_score  NUMERIC(3,2) CHECK (data_quality_score BETWEEN 0 AND 1),
    is_motion_artifact  BOOLEAN DEFAULT false,
    data_source         VARCHAR(30) NOT NULL DEFAULT 'device' CHECK (data_source IN (
                            'device', 'manual_entry', 'ehr_import', 'api'
                        )),

    -- Timing
    effective_at        TIMESTAMPTZ NOT NULL,           -- When the measurement was taken
    received_at         TIMESTAMPTZ NOT NULL DEFAULT now(),  -- When platform received it
    issued_at           TIMESTAMPTZ,                    -- When result was available

    -- FHIR mapping
    fhir_observation_id VARCHAR(255),
    fhir_status         VARCHAR(20) NOT NULL DEFAULT 'final' CHECK (fhir_status IN (
                            'registered', 'preliminary', 'final', 'amended',
                            'corrected', 'cancelled', 'entered-in-error', 'unknown'
                        )),

    -- Interpretation
    interpretation_code VARCHAR(20),                    -- 'N', 'L', 'H', 'LL', 'HH', 'A'

    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Partition by month on effective_at for query performance
-- (Requires PostgreSQL 12+ declarative partitioning)
-- CREATE TABLE observations (...) PARTITION BY RANGE (effective_at);

CREATE INDEX idx_observations_patient_time ON observations(patient_id, effective_at DESC);
CREATE INDEX idx_observations_type_time ON observations(observation_type, effective_at DESC);
CREATE INDEX idx_observations_loinc ON observations(loinc_code, effective_at DESC);
CREATE INDEX idx_observations_device ON observations(patient_device_id, effective_at DESC);
CREATE INDEX idx_observations_quality ON observations(data_quality_score)
    WHERE data_quality_score < 0.7;

-- =============================================================================
-- OBSERVATION REFERENCE RANGES: Per-observation normal ranges
-- =============================================================================
CREATE TABLE observation_reference_ranges (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    observation_type    VARCHAR(50) NOT NULL,
    loinc_code          VARCHAR(20) NOT NULL,
    population_group    VARCHAR(50) DEFAULT 'adult',   -- 'adult', 'pediatric', 'geriatric'
    low_value           NUMERIC(10,4),
    high_value          NUMERIC(10,4),
    unit                VARCHAR(20) NOT NULL,
    source              VARCHAR(100),                   -- 'AHA', 'ADA', 'WHO', etc.
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### Clinical Alerting

```sql
-- =============================================================================
-- ALERT RULES: Configurable threshold rules per patient or programme
-- =============================================================================
CREATE TABLE alert_rules (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL REFERENCES organizations(id),
    programme_id        UUID REFERENCES monitoring_programmes(id),
    patient_id          UUID REFERENCES patients(id),      -- NULL = programme-level rule
    name                VARCHAR(255) NOT NULL,
    observation_type    VARCHAR(50) NOT NULL,
    loinc_code          VARCHAR(20),

    -- Threshold configuration
    threshold_type      VARCHAR(30) NOT NULL CHECK (threshold_type IN (
                            'static_high', 'static_low', 'static_range',
                            'dynamic_deviation', 'trend_change', 'missing_data',
                            'ai_anomaly'
                        )),
    static_high_value   NUMERIC(10,4),
    static_low_value    NUMERIC(10,4),
    deviation_stddev    NUMERIC(5,2),                  -- For dynamic thresholds: # std devs
    trend_window_hours  INT,                           -- Window for trend analysis
    missing_data_hours  INT,                           -- Hours before missing-data alert

    -- Alert behaviour
    severity            VARCHAR(20) NOT NULL DEFAULT 'warning' CHECK (severity IN (
                            'info', 'warning', 'urgent', 'critical'
                        )),
    cooldown_minutes    INT NOT NULL DEFAULT 60,        -- Min time between repeat alerts
    requires_acknowledgement BOOLEAN NOT NULL DEFAULT true,
    auto_escalation_minutes INT,                        -- Auto-escalate if not acknowledged
    escalation_provider_id UUID REFERENCES providers(id),

    is_active           BOOLEAN NOT NULL DEFAULT true,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_alert_rules_patient ON alert_rules(patient_id) WHERE patient_id IS NOT NULL;
CREATE INDEX idx_alert_rules_programme ON alert_rules(programme_id) WHERE programme_id IS NOT NULL;

-- =============================================================================
-- ALERTS: Generated clinical alerts
-- =============================================================================
CREATE TABLE alerts (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    alert_rule_id       UUID REFERENCES alert_rules(id),
    patient_id          UUID NOT NULL REFERENCES patients(id),
    observation_id      UUID REFERENCES observations(id),
    programme_enrolment_id UUID REFERENCES programme_enrolments(id),

    severity            VARCHAR(20) NOT NULL,
    title               VARCHAR(500) NOT NULL,
    description         TEXT,

    -- The triggering values
    trigger_value       NUMERIC(10,4),
    trigger_unit        VARCHAR(20),
    threshold_value     NUMERIC(10,4),

    -- Status tracking
    status              VARCHAR(20) NOT NULL DEFAULT 'active' CHECK (status IN (
                            'active', 'acknowledged', 'in_progress', 'resolved',
                            'escalated', 'suppressed', 'false_positive'
                        )),
    acknowledged_at     TIMESTAMPTZ,
    acknowledged_by     UUID REFERENCES providers(id),
    resolved_at         TIMESTAMPTZ,
    resolved_by         UUID REFERENCES providers(id),
    resolution_notes    TEXT,

    -- AI triage
    ai_risk_score       NUMERIC(5,3),                  -- 0-1 probability of clinical significance
    ai_recommendation   TEXT,

    triggered_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_alerts_patient_status ON alerts(patient_id, status, triggered_at DESC);
CREATE INDEX idx_alerts_active ON alerts(status, severity, triggered_at DESC)
    WHERE status IN ('active', 'escalated');
CREATE INDEX idx_alerts_provider ON alerts(acknowledged_by) WHERE acknowledged_by IS NOT NULL;
```

### AI and ML Model Tracking

```sql
-- =============================================================================
-- PATIENT BASELINES: AI-computed per-patient baselines for dynamic thresholds
-- =============================================================================
CREATE TABLE patient_baselines (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    patient_id          UUID NOT NULL REFERENCES patients(id),
    observation_type    VARCHAR(50) NOT NULL,
    loinc_code          VARCHAR(20) NOT NULL,

    -- Statistical baseline
    baseline_mean       NUMERIC(10,4) NOT NULL,
    baseline_stddev     NUMERIC(10,4) NOT NULL,
    baseline_median     NUMERIC(10,4),
    baseline_p5         NUMERIC(10,4),                 -- 5th percentile
    baseline_p95        NUMERIC(10,4),                 -- 95th percentile
    sample_count        INT NOT NULL,
    window_start        TIMESTAMPTZ NOT NULL,
    window_end          TIMESTAMPTZ NOT NULL,

    -- Model metadata
    model_version       VARCHAR(50) NOT NULL,
    confidence_score    NUMERIC(3,2),
    computed_at         TIMESTAMPTZ NOT NULL DEFAULT now(),
    expires_at          TIMESTAMPTZ,                    -- When to recompute

    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (patient_id, observation_type, computed_at)
);

-- =============================================================================
-- DETERIORATION PREDICTIONS: 24-48 hour lookahead ML predictions
-- =============================================================================
CREATE TABLE deterioration_predictions (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    patient_id          UUID NOT NULL REFERENCES patients(id),
    model_name          VARCHAR(100) NOT NULL,
    model_version       VARCHAR(50) NOT NULL,

    prediction_type     VARCHAR(50) NOT NULL CHECK (prediction_type IN (
                            'hospitalization', 'er_visit', 'vital_decompensation',
                            'medication_non_adherence', 'fall_risk', 'general_deterioration'
                        )),
    probability         NUMERIC(5,4) NOT NULL CHECK (probability BETWEEN 0 AND 1),
    horizon_hours       INT NOT NULL,                   -- Prediction window (24, 48, etc.)
    contributing_factors TEXT[],                         -- Features driving the prediction
    explanation_text    TEXT,                            -- Human-readable explanation

    predicted_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    outcome_verified    BOOLEAN,
    outcome_actual      BOOLEAN,
    outcome_verified_at TIMESTAMPTZ,

    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_deterioration_patient ON deterioration_predictions(patient_id, predicted_at DESC);
CREATE INDEX idx_deterioration_high_risk ON deterioration_predictions(probability DESC)
    WHERE probability > 0.7;
```

### Care Plans and Tasks

```sql
-- =============================================================================
-- CARE PLANS: Clinical care plans per patient
-- =============================================================================
CREATE TABLE care_plans (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    patient_id          UUID NOT NULL REFERENCES patients(id),
    programme_enrolment_id UUID REFERENCES programme_enrolments(id),
    template_name       VARCHAR(255),                   -- e.g., 'CHF Management', 'Diabetes Type 2'
    title               VARCHAR(500) NOT NULL,
    description         TEXT,
    status              VARCHAR(20) NOT NULL DEFAULT 'active' CHECK (status IN (
                            'draft', 'active', 'on_hold', 'completed', 'revoked'
                        )),
    start_date          DATE NOT NULL,
    end_date            DATE,
    review_date         DATE,                           -- Next scheduled review
    fhir_careplan_id    VARCHAR(255),
    created_by          UUID REFERENCES providers(id),
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- =============================================================================
-- CARE PLAN GOALS: Measurable goals within a care plan
-- =============================================================================
CREATE TABLE care_plan_goals (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    care_plan_id        UUID NOT NULL REFERENCES care_plans(id),
    description         TEXT NOT NULL,
    observation_type    VARCHAR(50),
    target_value        NUMERIC(10,4),
    target_unit         VARCHAR(20),
    target_operator     VARCHAR(5) CHECK (target_operator IN ('<', '<=', '=', '>=', '>')),
    status              VARCHAR(20) NOT NULL DEFAULT 'in_progress',
    due_date            DATE,
    achieved_date       DATE,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- =============================================================================
-- TASKS: Care team task management
-- =============================================================================
CREATE TABLE tasks (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    patient_id          UUID NOT NULL REFERENCES patients(id),
    alert_id            UUID REFERENCES alerts(id),     -- Task triggered by alert
    care_plan_id        UUID REFERENCES care_plans(id),
    assigned_to         UUID REFERENCES providers(id),
    assigned_by         UUID REFERENCES providers(id),

    title               VARCHAR(500) NOT NULL,
    description         TEXT,
    task_type           VARCHAR(30) NOT NULL CHECK (task_type IN (
                            'follow_up_call', 'medication_review', 'vital_review',
                            'care_plan_update', 'patient_education', 'escalation',
                            'telehealth_schedule', 'device_troubleshoot', 'billing_review',
                            'documentation', 'other'
                        )),
    priority            VARCHAR(10) NOT NULL DEFAULT 'normal' CHECK (priority IN (
                            'low', 'normal', 'high', 'urgent'
                        )),
    status              VARCHAR(20) NOT NULL DEFAULT 'pending' CHECK (status IN (
                            'pending', 'in_progress', 'completed', 'cancelled', 'deferred'
                        )),
    due_at              TIMESTAMPTZ,
    completed_at        TIMESTAMPTZ,
    completed_by        UUID REFERENCES providers(id),
    completion_notes    TEXT,

    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_tasks_assigned ON tasks(assigned_to, status, due_at);
CREATE INDEX idx_tasks_patient ON tasks(patient_id, status);
```

### Billing and Reimbursement

```sql
-- =============================================================================
-- BILLING PERIODS: Monthly billing cycle tracking per enrolment
-- =============================================================================
CREATE TABLE billing_periods (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    programme_enrolment_id UUID NOT NULL REFERENCES programme_enrolments(id),
    patient_id          UUID NOT NULL REFERENCES patients(id),
    period_start        DATE NOT NULL,
    period_end          DATE NOT NULL,

    -- CPT 99454: Device data transmission (>= 16 days)
    transmission_day_count INT NOT NULL DEFAULT 0,
    is_99454_eligible   BOOLEAN GENERATED ALWAYS AS (transmission_day_count >= 16) STORED,

    -- CPT 99457: Initial 20 min clinical time
    clinical_time_minutes INT NOT NULL DEFAULT 0,
    is_99457_eligible   BOOLEAN GENERATED ALWAYS AS (clinical_time_minutes >= 20) STORED,

    -- CPT 99458: Additional 20 min increments
    additional_time_increments INT GENERATED ALWAYS AS (
        GREATEST(0, (clinical_time_minutes - 20) / 20)
    ) STORED,

    -- CPT 99453: Initial setup (one-time)
    setup_billed        BOOLEAN NOT NULL DEFAULT false,

    billing_status      VARCHAR(20) NOT NULL DEFAULT 'tracking' CHECK (billing_status IN (
                            'tracking', 'ready', 'submitted', 'paid', 'denied', 'appealed'
                        )),

    -- Provider who performed clinical time
    billing_provider_id UUID REFERENCES providers(id),
    supervising_provider_id UUID REFERENCES providers(id),

    -- Claim details
    claim_id            VARCHAR(100),
    submitted_at        TIMESTAMPTZ,
    paid_at             TIMESTAMPTZ,
    paid_amount         NUMERIC(10,2),
    denial_reason       VARCHAR(500),

    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (programme_enrolment_id, period_start)
);

CREATE INDEX idx_billing_periods_status ON billing_periods(billing_status, period_end);
CREATE INDEX idx_billing_periods_patient ON billing_periods(patient_id, period_start DESC);

-- =============================================================================
-- CLINICAL TIME ENTRIES: Individual time tracking for CPT 99457/99458
-- =============================================================================
CREATE TABLE clinical_time_entries (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    billing_period_id   UUID NOT NULL REFERENCES billing_periods(id),
    provider_id         UUID NOT NULL REFERENCES providers(id),
    patient_id          UUID NOT NULL REFERENCES patients(id),

    activity_type       VARCHAR(50) NOT NULL CHECK (activity_type IN (
                            'data_review', 'phone_call', 'video_visit',
                            'secure_message', 'care_plan_update',
                            'care_coordination', 'documentation'
                        )),
    duration_minutes    INT NOT NULL CHECK (duration_minutes > 0),
    description         TEXT,
    is_interactive      BOOLEAN NOT NULL DEFAULT false,  -- CMS requires interactive communication
    started_at          TIMESTAMPTZ NOT NULL,
    ended_at            TIMESTAMPTZ NOT NULL,

    -- Exclude time on days with E/M services (CMS rule)
    em_service_on_date  BOOLEAN NOT NULL DEFAULT false,
    is_billable         BOOLEAN GENERATED ALWAYS AS (
        NOT em_service_on_date AND duration_minutes > 0
    ) STORED,

    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_clinical_time_billing ON clinical_time_entries(billing_period_id);
CREATE INDEX idx_clinical_time_provider ON clinical_time_entries(provider_id, started_at);

-- =============================================================================
-- TRANSMISSION DAYS: Track which days a patient transmitted data (for 99454)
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

### Patient Engagement and Communication

```sql
-- =============================================================================
-- PATIENT MESSAGES: Asynchronous communication between care team and patient
-- =============================================================================
CREATE TABLE patient_messages (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    patient_id          UUID NOT NULL REFERENCES patients(id),
    sender_type         VARCHAR(10) NOT NULL CHECK (sender_type IN ('provider', 'patient', 'system')),
    sender_provider_id  UUID REFERENCES providers(id),
    subject             VARCHAR(500),
    body                TEXT NOT NULL,
    message_type        VARCHAR(30) NOT NULL DEFAULT 'general' CHECK (message_type IN (
                            'general', 'alert_followup', 'education', 'reminder',
                            'ai_checkin', 'symptom_report', 'medication_reminder'
                        )),
    is_read             BOOLEAN NOT NULL DEFAULT false,
    read_at             TIMESTAMPTZ,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_patient_messages_patient ON patient_messages(patient_id, created_at DESC);
CREATE INDEX idx_patient_messages_unread ON patient_messages(patient_id)
    WHERE is_read = false;

-- =============================================================================
-- PATIENT EDUCATION: Condition-specific educational content assignments
-- =============================================================================
CREATE TABLE education_content (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    title               VARCHAR(500) NOT NULL,
    content_type        VARCHAR(20) NOT NULL CHECK (content_type IN (
                            'article', 'video', 'infographic', 'checklist', 'quiz'
                        )),
    condition_category  VARCHAR(100),                   -- e.g., 'hypertension', 'diabetes_type2'
    body                TEXT,
    media_url           VARCHAR(1000),
    reading_time_minutes INT,
    language            VARCHAR(10) NOT NULL DEFAULT 'en',
    is_active           BOOLEAN NOT NULL DEFAULT true,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE patient_education_assignments (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    patient_id          UUID NOT NULL REFERENCES patients(id),
    content_id          UUID NOT NULL REFERENCES education_content(id),
    assigned_by         UUID REFERENCES providers(id),
    assigned_at         TIMESTAMPTZ NOT NULL DEFAULT now(),
    viewed_at           TIMESTAMPTZ,
    completed_at        TIMESTAMPTZ,
    quiz_score          NUMERIC(5,2)
);
```

### EHR Integration and FHIR

```sql
-- =============================================================================
-- FHIR SYNC LOG: Track synchronization with external EHR/FHIR servers
-- =============================================================================
CREATE TABLE fhir_sync_log (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL REFERENCES organizations(id),
    patient_id          UUID REFERENCES patients(id),
    direction           VARCHAR(10) NOT NULL CHECK (direction IN ('inbound', 'outbound')),
    resource_type       VARCHAR(50) NOT NULL,            -- 'Patient', 'Observation', 'Device', etc.
    fhir_resource_id    VARCHAR(255),
    local_resource_id   UUID,
    operation           VARCHAR(10) NOT NULL CHECK (operation IN (
                            'create', 'update', 'delete', 'read'
                        )),
    status              VARCHAR(20) NOT NULL CHECK (status IN (
                            'pending', 'success', 'failed', 'conflict'
                        )),
    error_message       TEXT,
    request_payload     TEXT,
    response_payload    TEXT,
    synced_at           TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_fhir_sync_org ON fhir_sync_log(organization_id, synced_at DESC);
CREATE INDEX idx_fhir_sync_failed ON fhir_sync_log(status, synced_at DESC)
    WHERE status = 'failed';

-- =============================================================================
-- EHR PROGRESS NOTES: AI-generated clinical summaries for EHR
-- =============================================================================
CREATE TABLE ehr_progress_notes (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    patient_id          UUID NOT NULL REFERENCES patients(id),
    billing_period_id   UUID REFERENCES billing_periods(id),
    provider_id         UUID REFERENCES providers(id),

    generated_narrative TEXT NOT NULL,                    -- AI-generated text
    model_version       VARCHAR(50),
    reviewed_by         UUID REFERENCES providers(id),
    reviewed_at         TIMESTAMPTZ,
    approved            BOOLEAN,
    edits_made          TEXT,                             -- Clinician edits to AI draft
    pushed_to_ehr       BOOLEAN NOT NULL DEFAULT false,
    pushed_at           TIMESTAMPTZ,
    fhir_document_id    VARCHAR(255),

    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### Audit Trail

```sql
-- =============================================================================
-- AUDIT LOG: HIPAA-compliant access and modification tracking
-- =============================================================================
CREATE TABLE audit_log (
    id                  BIGSERIAL PRIMARY KEY,
    event_time          TIMESTAMPTZ NOT NULL DEFAULT now(),
    user_id             UUID,                            -- Provider or system user
    user_type           VARCHAR(20) NOT NULL CHECK (user_type IN (
                            'provider', 'patient', 'system', 'admin', 'integration'
                        )),
    patient_id          UUID,                            -- Which patient's data was accessed
    action              VARCHAR(20) NOT NULL CHECK (action IN (
                            'create', 'read', 'update', 'delete', 'export',
                            'login', 'logout', 'print', 'download', 'fhir_sync'
                        )),
    resource_type       VARCHAR(50) NOT NULL,
    resource_id         UUID,
    description         TEXT,
    ip_address          INET,
    user_agent          VARCHAR(500),
    old_values          JSONB,                           -- Pre-change state
    new_values          JSONB,                           -- Post-change state
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Partition audit_log by month for retention management
-- CREATE TABLE audit_log (...) PARTITION BY RANGE (event_time);

CREATE INDEX idx_audit_patient ON audit_log(patient_id, event_time DESC);
CREATE INDEX idx_audit_user ON audit_log(user_id, event_time DESC);
CREATE INDEX idx_audit_action ON audit_log(action, event_time DESC);
```

### Row-Level Security

```sql
-- =============================================================================
-- ROW-LEVEL SECURITY: Ensure providers only see patients in their organization
-- =============================================================================
ALTER TABLE patients ENABLE ROW LEVEL SECURITY;

CREATE POLICY patients_org_isolation ON patients
    USING (organization_id = current_setting('app.current_org_id')::UUID);

ALTER TABLE observations ENABLE ROW LEVEL SECURITY;

CREATE POLICY observations_org_isolation ON observations
    USING (patient_id IN (
        SELECT id FROM patients
        WHERE organization_id = current_setting('app.current_org_id')::UUID
    ));

-- Similar policies for alerts, tasks, billing_periods, etc.
```

---

## Pros

1. **Strong referential integrity**: Foreign keys enforce that every observation links to a real patient and device, every alert to a real observation, every billing entry to a real enrolment. This prevents orphaned records, which is critical for billing accuracy and clinical safety.

2. **HIPAA compliance by design**: pgAudit captures all access, row-level security enforces organisation isolation, pgcrypto handles column-level encryption of PHI fields, and the audit_log table provides a complete modification history for compliance audits.

3. **Predictable query performance**: Well-indexed normalized tables support the dashboard queries care teams need: "show me all active alerts for my patients sorted by severity," "calculate billable time for this month," "trend this patient's blood pressure over 90 days." These are standard B-tree index queries with predictable cost.

4. **Billing precision**: The billing model with generated columns (is_99454_eligible, is_99457_eligible, additional_time_increments) computes billing eligibility at write time, preventing billing errors from application-level calculation bugs. The transmission_days table provides an auditable record for CMS compliance.

5. **FHIR mapping clarity**: Each table maps cleanly to a FHIR R4 resource type (patients to Patient, observations to Observation, patient_devices to Device, care_plans to CarePlan), making bidirectional EHR sync straightforward to implement.

6. **Mature tooling**: PostgreSQL's ecosystem (pgAdmin, DBeaver, Flyway, pgBackRest, Barman) is well-understood by healthcare IT teams. Hiring PostgreSQL expertise is easier than for specialized databases.

---

## Cons

1. **Write bottleneck at scale**: A busy RPM platform monitoring 50,000 patients with CGM (readings every 5 minutes) generates approximately 14.4 million observation rows per day. A single PostgreSQL instance will struggle with this write load without aggressive partitioning and potentially write replicas — at which point the complexity approaches a time-series database anyway.

2. **Schema rigidity for new device types**: Adding a new observation type (e.g., continuous respiratory rate from a wearable patch) requires ALTER TABLE to add columns or a schema migration. The observations table already has CGM-specific columns (cgm_trend_arrow) that are null for all non-CGM observations, hinting at the problem of widening tables.

3. **No native time-series optimization**: Queries like "compute the 7-day moving average of blood glucose for all diabetic patients" require window functions over potentially millions of rows. PostgreSQL can do this, but a purpose-built time-series engine would do it faster with less CPU.

4. **Partitioning complexity**: The observations table must be partitioned by time (and possibly patient_id) to remain performant. PostgreSQL's declarative partitioning works but requires operational attention: creating new partitions, managing retention, handling cross-partition queries.

5. **Alert rule evaluation overhead**: Evaluating dynamic threshold rules against streaming observations requires polling or triggers. PostgreSQL LISTEN/NOTIFY can help, but it is not a streaming engine — high-frequency alert evaluation at CGM cadences will stress the database.

6. **Reporting contention**: Large analytical queries (population-level programme performance, billing reports across thousands of patients) compete for resources with the OLTP workload. Read replicas can mitigate this but add operational complexity.

---

## Migration and Scaling Considerations

### Partitioning Strategy

The `observations` table is the highest-volume table and should be partitioned from day one:

```sql
CREATE TABLE observations (
    -- columns as above
) PARTITION BY RANGE (effective_at);

-- Create monthly partitions
CREATE TABLE observations_2026_01 PARTITION OF observations
    FOR VALUES FROM ('2026-01-01') TO ('2026-02-01');
CREATE TABLE observations_2026_02 PARTITION OF observations
    FOR VALUES FROM ('2026-02-01') TO ('2026-03-01');
-- ... automated via pg_partman extension
```

Use `pg_partman` to automate partition creation and retention. Set retention to 7 years for regulatory compliance (some states require longer than HIPAA's 6-year minimum).

### Read Replicas

Deploy at least one streaming replica for:
- Care team dashboards (read-heavy)
- Population analytics and reporting
- Billing report generation
- AI/ML model training data extraction

### Connection Pooling

PgBouncer in transaction mode is essential. A care team dashboard with 200 concurrent nurses generates 200+ connections, which exceeds PostgreSQL's default max_connections and degrades performance.

### Backup and Disaster Recovery

- **Continuous WAL archiving** to object storage (S3/GCS) via pgBackRest
- **Point-in-time recovery** capability required by HIPAA
- **Cross-region replication** for disaster recovery
- **Retention**: Minimum 6 years per HIPAA, 7-10 years recommended
- **Encryption**: Backups must be encrypted at rest (AES-256)

### Scaling Path

| Patient Count | Architecture |
|--------------|-------------|
| < 5,000 | Single PostgreSQL instance, 16 GB RAM, SSD |
| 5,000 - 25,000 | Primary + read replica, 64 GB RAM, partitioned observations |
| 25,000 - 100,000 | Primary + 2-3 read replicas, pg_partman, consider TimescaleDB extension |
| > 100,000 | Evaluate hybrid model (suggestion 3 or 4), Citus for horizontal sharding |

### Data Retention and Archival

```sql
-- Archive observations older than 2 years to cold storage
-- Keep recent data hot for clinical use
CREATE TABLE observations_archive (LIKE observations INCLUDING ALL);

-- Move old partitions to archive with compression
-- pg_partman can automate this with retention policies
```

### Version Migration

Use Flyway or Liquibase with a strict convention:
- All migrations are forward-only (no rollback scripts in production for PHI safety)
- Each migration is idempotent where possible
- PHI columns are never dropped, only soft-deprecated
- Schema changes are deployed during maintenance windows with read-only mode

---

## Technology Recommendations

| Concern | Recommendation |
|---------|---------------|
| Primary Database | PostgreSQL 16+ with pgcrypto, pgAudit, pg_partman |
| Connection Pool | PgBouncer in transaction mode |
| Encryption | pgcrypto for PHI columns, TLS 1.3 in transit, AES-256 volume encryption |
| Backup | pgBackRest with S3-compatible storage, continuous WAL archiving |
| Monitoring | pg_stat_statements + Prometheus + Grafana |
| Migration | Flyway with versioned SQL migrations |
| Replication | Streaming replication with at least 1 read replica |
| Audit | pgAudit extension + application-level audit_log table |
| Key Management | AWS KMS, GCP Cloud KMS, or HashiCorp Vault |

This model is the right starting point for teams with strong PostgreSQL experience who are building an MVP or serving small-to-medium practices (under 25,000 patients). It provides the strongest guarantees for data integrity and regulatory compliance, at the cost of operational complexity as the platform scales to high-volume continuous monitoring use cases.
