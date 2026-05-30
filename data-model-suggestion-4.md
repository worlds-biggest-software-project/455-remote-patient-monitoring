# Data Model Suggestion 4: Time-Series Specialised Hybrid (TimescaleDB + PostgreSQL)

## Overview

This model recognises that remote patient monitoring is fundamentally a **time-series problem wrapped in a clinical workflow application**. The vast majority of data volume comes from device observations arriving continuously over time — blood pressure readings, CGM glucose values every 5 minutes, heart rate streams, SpO2 measurements, activity data. This time-series data has specific access patterns: recent data is queried frequently, older data is queried in aggregate, trend analysis dominates clinical decision-making, and retention spans years.

Rather than fighting PostgreSQL's general-purpose storage engine to handle time-series workloads (via partitioning hacks, manual aggregation tables, and operational complexity), this model uses **TimescaleDB** — a PostgreSQL extension purpose-built for time-series data. TimescaleDB adds hypertables (automatic time-based partitioning), continuous aggregates (materialised views that auto-refresh), native compression (90%+ storage reduction for historical data), and data retention policies — all while remaining fully compatible with standard SQL and the PostgreSQL ecosystem.

The architecture is a **two-layer hybrid**:

1. **TimescaleDB hypertables** for all high-volume, time-stamped clinical data: observations, alerts, device telemetry, audit events, and ML predictions.
2. **Standard PostgreSQL tables** for relational entities: patients, providers, organizations, care teams, billing, and care plans.

Both layers live in the same PostgreSQL instance (TimescaleDB is an extension, not a separate database), so foreign keys, JOINs, transactions, and pgcrypto all work across both layers. This gives the platform time-series performance without the operational penalty of polyglot persistence.

---

## Technology Stack

| Component | Technology | Rationale |
|-----------|-----------|-----------|
| Database Engine | PostgreSQL 16+ with TimescaleDB 2.x extension | Single database for both relational and time-series data |
| Time-Series Layer | TimescaleDB hypertables | Automatic partitioning, compression, continuous aggregates |
| Continuous Aggregates | TimescaleDB continuous aggregates | Auto-refreshing materialized views at multiple time granularities |
| Compression | TimescaleDB native compression | 90-95% storage reduction for historical observation data |
| Retention | TimescaleDB retention policies | Automated data lifecycle management |
| Encryption | pgcrypto + volume encryption | HIPAA-compliant PHI protection |
| Audit | pgAudit extension | Access logging for compliance |
| Real-time | TimescaleDB + LISTEN/NOTIFY or Kafka | Real-time alert evaluation on observation streams |
| Visualization | Grafana (native TimescaleDB support) | Clinical dashboards and trend charts |

---

## Complete Schema Definition

### Standard PostgreSQL Tables (Relational Core)

The relational tables for patients, providers, organizations, care teams, programmes, and enrolments follow the same structure as Suggestion 1. They are standard PostgreSQL tables — TimescaleDB does not change how these work.

```sql
-- =============================================================================
-- ORGANIZATIONS (standard PostgreSQL table)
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
    address_line1       VARCHAR(255),
    address_line2       VARCHAR(255),
    city                VARCHAR(100),
    state               VARCHAR(2),
    zip_code            VARCHAR(10),
    phone               VARCHAR(20),
    fhir_endpoint_url   VARCHAR(500),
    ehr_system          VARCHAR(50),
    timezone            VARCHAR(50) NOT NULL DEFAULT 'America/New_York',
    is_active           BOOLEAN NOT NULL DEFAULT true,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- =============================================================================
-- PATIENTS (standard PostgreSQL table)
-- =============================================================================
CREATE TABLE patients (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL REFERENCES organizations(id),
    mrn                 VARCHAR(50) NOT NULL,
    fhir_patient_id     VARCHAR(255),
    first_name          VARCHAR(100) NOT NULL,
    last_name           VARCHAR(100) NOT NULL,
    date_of_birth       DATE NOT NULL,
    gender              VARCHAR(20) NOT NULL,
    ssn_encrypted       BYTEA,
    email               VARCHAR(255),
    phone_primary       VARCHAR(20),
    address_line1       VARCHAR(255),
    city                VARCHAR(100),
    state               VARCHAR(2),
    zip_code            VARCHAR(10),
    preferred_language  VARCHAR(10) DEFAULT 'en',
    enrollment_date     DATE NOT NULL,
    disenrollment_date  DATE,
    status              VARCHAR(20) NOT NULL DEFAULT 'active',
    risk_score          NUMERIC(5,2),
    risk_tier           VARCHAR(20),
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organization_id, mrn)
);

CREATE INDEX idx_patients_org_status ON patients(organization_id, status);
CREATE INDEX idx_patients_risk ON patients(risk_tier) WHERE status = 'active';

-- =============================================================================
-- PROVIDERS (standard PostgreSQL table)
-- =============================================================================
CREATE TABLE providers (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL REFERENCES organizations(id),
    npi                 VARCHAR(10) UNIQUE,
    first_name          VARCHAR(100) NOT NULL,
    last_name           VARCHAR(100) NOT NULL,
    email               VARCHAR(255) NOT NULL,
    role                VARCHAR(50) NOT NULL,
    specialty           VARCHAR(100),
    is_billing_provider BOOLEAN NOT NULL DEFAULT false,
    is_active           BOOLEAN NOT NULL DEFAULT true,
    fhir_practitioner_id VARCHAR(255),
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- =============================================================================
-- CARE TEAMS, PROGRAMMES, ENROLMENTS (standard PostgreSQL tables)
-- Same as Suggestion 1 — omitted for brevity
-- =============================================================================

-- DEVICE TYPES (standard PostgreSQL)
CREATE TABLE device_types (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name                VARCHAR(100) NOT NULL,
    category            VARCHAR(50) NOT NULL,
    manufacturer        VARCHAR(100),
    model               VARCHAR(100),
    connectivity        VARCHAR(20) NOT NULL,
    ieee_11073_profile  VARCHAR(50),
    fda_clearance_number VARCHAR(50),
    supported_loinc_codes TEXT[],
    is_active           BOOLEAN NOT NULL DEFAULT true,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- PATIENT DEVICES (standard PostgreSQL)
CREATE TABLE patient_devices (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    patient_id          UUID NOT NULL REFERENCES patients(id),
    device_type_id      UUID NOT NULL REFERENCES device_types(id),
    serial_number       VARCHAR(100),
    mac_address         VARCHAR(17),
    firmware_version    VARCHAR(50),
    assigned_date       DATE NOT NULL,
    returned_date       DATE,
    status              VARCHAR(20) NOT NULL DEFAULT 'active',
    last_sync_at        TIMESTAMPTZ,
    battery_level       SMALLINT,
    fhir_device_id      VARCHAR(255),
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_patient_devices_patient ON patient_devices(patient_id, status);

-- MONITORING PROGRAMMES (standard PostgreSQL)
CREATE TABLE monitoring_programmes (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL REFERENCES organizations(id),
    name                VARCHAR(255) NOT NULL,
    type                VARCHAR(10) NOT NULL CHECK (type IN ('RPM', 'CCM', 'RTM', 'PCM', 'TCM')),
    required_reading_days_per_month INT NOT NULL DEFAULT 16,
    is_active           BOOLEAN NOT NULL DEFAULT true,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- PROGRAMME ENROLMENTS (standard PostgreSQL)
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
```

### TimescaleDB Hypertables (Time-Series Core)

```sql
-- =============================================================================
-- ENABLE TIMESCALEDB
-- =============================================================================
CREATE EXTENSION IF NOT EXISTS timescaledb;

-- =============================================================================
-- OBSERVATIONS HYPERTABLE: The primary time-series table
-- TimescaleDB automatically partitions this by time into chunks
-- =============================================================================
CREATE TABLE observations (
    -- TimescaleDB requires the time column in the primary key for hypertables
    -- Using a composite key instead of UUID PK
    time                TIMESTAMPTZ NOT NULL,           -- When the measurement was taken
    id                  UUID NOT NULL DEFAULT gen_random_uuid(),
    patient_id          UUID NOT NULL,                  -- FK enforced at app level for hypertables
    patient_device_id   UUID,
    programme_enrolment_id UUID,

    -- Observation classification
    observation_type    VARCHAR(50) NOT NULL,
    loinc_code          VARCHAR(20) NOT NULL,

    -- Primary numeric value (for aggregation)
    value_numeric       NUMERIC(10,4),
    value_unit          VARCHAR(20),

    -- Blood pressure components (most common multi-value observation)
    systolic            NUMERIC(6,2),
    diastolic           NUMERIC(6,2),
    mean_arterial_pressure NUMERIC(6,2),

    -- Glucose (second most common in RPM)
    glucose_mg_dl       NUMERIC(8,2),
    cgm_trend_arrow     VARCHAR(20),
    cgm_rate_of_change  NUMERIC(6,2),

    -- Data quality and provenance
    data_quality_score  NUMERIC(3,2),
    is_motion_artifact  BOOLEAN DEFAULT false,
    data_source         VARCHAR(30) NOT NULL DEFAULT 'device',
    fhir_status         VARCHAR(20) NOT NULL DEFAULT 'final',
    interpretation_code VARCHAR(20),

    -- Additional values as JSONB (for less common observation types)
    extended_values     JSONB,
    /*
        For spirometry:
        { "fev1": 3.2, "fvc": 4.1, "fev1_fvc_ratio": 0.78, "pef": 480 }

        For sleep:
        { "total_minutes": 420, "deep_minutes": 95, "rem_minutes": 90, "score": 82 }

        For activity:
        { "steps": 8432, "distance_m": 6200, "calories": 320, "active_min": 45 }

        For ECG:
        { "rhythm": "normal_sinus", "pr_ms": 160, "qrs_ms": 88, "waveform_ref": "s3://..." }
    */

    received_at         TIMESTAMPTZ NOT NULL DEFAULT now(),
    fhir_observation_id VARCHAR(255)
);

-- Convert to hypertable: auto-partition by time in 1-day chunks
-- (chunk_time_interval chosen for RPM: enough data per chunk for compression,
--  small enough for efficient pruning)
SELECT create_hypertable('observations', 'time',
    chunk_time_interval => INTERVAL '1 day',
    if_not_exists => TRUE
);

-- =============================================================================
-- INDEXES ON HYPERTABLE
-- TimescaleDB automatically creates a time index; add composite indexes
-- =============================================================================

-- Patient's readings over time (the most common query)
CREATE INDEX idx_obs_patient_time ON observations(patient_id, time DESC);

-- Patient's readings by type over time
CREATE INDEX idx_obs_patient_type_time ON observations(patient_id, observation_type, time DESC);

-- Organization-wide queries (via patient join)
-- For dashboard: "all readings for my patients in the last 24 hours"

-- Data quality filtering
CREATE INDEX idx_obs_quality ON observations(data_quality_score, time DESC)
    WHERE data_quality_score < 0.7;

-- LOINC code lookups (for FHIR export)
CREATE INDEX idx_obs_loinc ON observations(loinc_code, time DESC);

-- =============================================================================
-- ENABLE COMPRESSION on observations
-- Compress chunks older than 7 days: still queryable but 90%+ smaller
-- =============================================================================
ALTER TABLE observations SET (
    timescaledb.compress,
    timescaledb.compress_segmentby = 'patient_id, observation_type',
    timescaledb.compress_orderby = 'time DESC'
);

-- Automatically compress chunks older than 7 days
SELECT add_compression_policy('observations', INTERVAL '7 days');

-- =============================================================================
-- DATA RETENTION: Keep raw data for 3 years, aggregates for 10 years
-- =============================================================================
SELECT add_retention_policy('observations', INTERVAL '3 years');


-- =============================================================================
-- CONTINUOUS AGGREGATES: Auto-refreshing multi-resolution summaries
-- These replace manual materialized views and eliminate the need for
-- application-level aggregation code
-- =============================================================================

-- -----------------------------------------------------------------------------
-- HOURLY aggregates: For 24-hour trend charts and recent clinical review
-- -----------------------------------------------------------------------------
CREATE MATERIALIZED VIEW observations_hourly
WITH (timescaledb.continuous) AS
SELECT
    time_bucket('1 hour', time) AS bucket,
    patient_id,
    observation_type,
    loinc_code,

    -- Aggregate statistics
    COUNT(*) AS reading_count,
    AVG(value_numeric) AS value_avg,
    MIN(value_numeric) AS value_min,
    MAX(value_numeric) AS value_max,
    percentile_agg(value_numeric) AS value_percentile,

    -- Blood pressure aggregates
    AVG(systolic) AS systolic_avg,
    MIN(systolic) AS systolic_min,
    MAX(systolic) AS systolic_max,
    AVG(diastolic) AS diastolic_avg,

    -- Glucose aggregates
    AVG(glucose_mg_dl) AS glucose_avg,
    MIN(glucose_mg_dl) AS glucose_min,
    MAX(glucose_mg_dl) AS glucose_max,

    -- Quality metrics
    AVG(data_quality_score) AS avg_quality,
    COUNT(*) FILTER (WHERE is_motion_artifact) AS artifact_count

FROM observations
GROUP BY bucket, patient_id, observation_type, loinc_code
WITH NO DATA;

-- Auto-refresh: materialise new data every 30 minutes, look back 2 hours
SELECT add_continuous_aggregate_policy('observations_hourly',
    start_offset    => INTERVAL '2 hours',
    end_offset      => INTERVAL '30 minutes',
    schedule_interval => INTERVAL '30 minutes'
);

-- -----------------------------------------------------------------------------
-- DAILY aggregates: For 30/90-day trend charts, billing calculations
-- -----------------------------------------------------------------------------
CREATE MATERIALIZED VIEW observations_daily
WITH (timescaledb.continuous) AS
SELECT
    time_bucket('1 day', time) AS bucket,
    patient_id,
    observation_type,
    loinc_code,

    COUNT(*) AS reading_count,
    AVG(value_numeric) AS value_avg,
    MIN(value_numeric) AS value_min,
    MAX(value_numeric) AS value_max,

    AVG(systolic) AS systolic_avg,
    MIN(systolic) AS systolic_min,
    MAX(systolic) AS systolic_max,
    AVG(diastolic) AS diastolic_avg,
    MIN(diastolic) AS diastolic_min,
    MAX(diastolic) AS diastolic_max,

    AVG(glucose_mg_dl) AS glucose_avg,
    MIN(glucose_mg_dl) AS glucose_min,
    MAX(glucose_mg_dl) AS glucose_max,

    -- Time-in-range for glucose (critical for diabetes management)
    COUNT(*) FILTER (WHERE glucose_mg_dl < 54) AS glucose_very_low_count,
    COUNT(*) FILTER (WHERE glucose_mg_dl >= 54 AND glucose_mg_dl < 70) AS glucose_low_count,
    COUNT(*) FILTER (WHERE glucose_mg_dl >= 70 AND glucose_mg_dl <= 180) AS glucose_in_range_count,
    COUNT(*) FILTER (WHERE glucose_mg_dl > 180 AND glucose_mg_dl <= 250) AS glucose_high_count,
    COUNT(*) FILTER (WHERE glucose_mg_dl > 250) AS glucose_very_high_count,

    AVG(data_quality_score) AS avg_quality,
    COUNT(*) FILTER (WHERE is_motion_artifact) AS artifact_count,

    -- First and last reading times (for adherence tracking)
    MIN(time) AS first_reading_at,
    MAX(time) AS last_reading_at

FROM observations
GROUP BY bucket, patient_id, observation_type, loinc_code
WITH NO DATA;

SELECT add_continuous_aggregate_policy('observations_daily',
    start_offset    => INTERVAL '3 days',
    end_offset      => INTERVAL '1 day',
    schedule_interval => INTERVAL '1 hour'
);

-- Enable compression on daily aggregates too
ALTER MATERIALIZED VIEW observations_daily SET (
    timescaledb.compress = true
);

SELECT add_compression_policy('observations_daily', INTERVAL '90 days');

-- -----------------------------------------------------------------------------
-- WEEKLY aggregates: For population analytics and long-term trends
-- Built on top of daily aggregates (hierarchical continuous aggregates)
-- -----------------------------------------------------------------------------
CREATE MATERIALIZED VIEW observations_weekly
WITH (timescaledb.continuous) AS
SELECT
    time_bucket('1 week', bucket) AS bucket,
    patient_id,
    observation_type,
    loinc_code,

    SUM(reading_count) AS reading_count,
    AVG(value_avg) AS value_avg,
    MIN(value_min) AS value_min,
    MAX(value_max) AS value_max,

    AVG(systolic_avg) AS systolic_avg,
    AVG(diastolic_avg) AS diastolic_avg,
    AVG(glucose_avg) AS glucose_avg,

    -- Adherence: days with at least one reading
    COUNT(*) FILTER (WHERE reading_count > 0) AS days_with_readings,

    -- Glucose time-in-range (weekly)
    SUM(glucose_in_range_count) AS glucose_in_range_total,
    SUM(glucose_very_low_count + glucose_low_count + glucose_in_range_count +
        glucose_high_count + glucose_very_high_count) AS glucose_total_readings

FROM observations_daily
GROUP BY time_bucket('1 week', bucket), patient_id, observation_type, loinc_code
WITH NO DATA;

SELECT add_continuous_aggregate_policy('observations_weekly',
    start_offset    => INTERVAL '2 weeks',
    end_offset      => INTERVAL '1 week',
    schedule_interval => INTERVAL '1 day'
);
```

### Device Telemetry Hypertable

```sql
-- =============================================================================
-- DEVICE TELEMETRY: Connectivity, battery, sync status over time
-- Lower volume than observations, but still time-series
-- =============================================================================
CREATE TABLE device_telemetry (
    time                TIMESTAMPTZ NOT NULL,
    patient_device_id   UUID NOT NULL,
    patient_id          UUID NOT NULL,

    event_type          VARCHAR(30) NOT NULL CHECK (event_type IN (
                            'sync', 'battery_report', 'connection',
                            'disconnection', 'error', 'firmware_update',
                            'calibration'
                        )),
    battery_level       SMALLINT,
    signal_strength_dbm INT,
    firmware_version    VARCHAR(50),
    sync_observation_count INT,
    error_code          VARCHAR(50),
    error_message       VARCHAR(500),
    metadata            JSONB DEFAULT '{}'
);

SELECT create_hypertable('device_telemetry', 'time',
    chunk_time_interval => INTERVAL '7 days'
);

CREATE INDEX idx_device_telemetry_device ON device_telemetry(patient_device_id, time DESC);
CREATE INDEX idx_device_telemetry_patient ON device_telemetry(patient_id, time DESC);

-- Compress after 30 days
ALTER TABLE device_telemetry SET (
    timescaledb.compress,
    timescaledb.compress_segmentby = 'patient_device_id',
    timescaledb.compress_orderby = 'time DESC'
);
SELECT add_compression_policy('device_telemetry', INTERVAL '30 days');
SELECT add_retention_policy('device_telemetry', INTERVAL '2 years');
```

### Alerts Hypertable

```sql
-- =============================================================================
-- ALERT RULES: Standard PostgreSQL table (low volume, relational)
-- =============================================================================
CREATE TABLE alert_rules (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL REFERENCES organizations(id),
    programme_id        UUID REFERENCES monitoring_programmes(id),
    patient_id          UUID REFERENCES patients(id),
    name                VARCHAR(255) NOT NULL,
    observation_type    VARCHAR(50) NOT NULL,
    loinc_code          VARCHAR(20),

    threshold_type      VARCHAR(30) NOT NULL,
    static_high_value   NUMERIC(10,4),
    static_low_value    NUMERIC(10,4),
    deviation_stddev    NUMERIC(5,2),
    trend_window_hours  INT,
    missing_data_hours  INT,

    severity            VARCHAR(20) NOT NULL DEFAULT 'warning',
    cooldown_minutes    INT NOT NULL DEFAULT 60,
    requires_acknowledgement BOOLEAN NOT NULL DEFAULT true,
    auto_escalation_minutes INT,
    escalation_provider_id UUID REFERENCES providers(id),

    is_active           BOOLEAN NOT NULL DEFAULT true,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- =============================================================================
-- ALERTS: Time-series table for alert history and analytics
-- Using a hypertable allows efficient queries like "alert count by hour"
-- and "mean time to acknowledgement over the last 30 days"
-- =============================================================================
CREATE TABLE alerts (
    time                TIMESTAMPTZ NOT NULL,           -- triggered_at
    id                  UUID NOT NULL DEFAULT gen_random_uuid(),
    alert_rule_id       UUID,
    patient_id          UUID NOT NULL,
    observation_id      UUID,

    severity            VARCHAR(20) NOT NULL,
    title               VARCHAR(500) NOT NULL,
    description         TEXT,
    trigger_value       NUMERIC(10,4),
    trigger_unit        VARCHAR(20),
    threshold_value     NUMERIC(10,4),

    status              VARCHAR(20) NOT NULL DEFAULT 'active',
    acknowledged_at     TIMESTAMPTZ,
    acknowledged_by     UUID,
    resolved_at         TIMESTAMPTZ,
    resolved_by         UUID,
    resolution_notes    TEXT,

    ai_risk_score       NUMERIC(5,3),
    ai_recommendation   TEXT,

    -- Timing metrics (for analytics)
    time_to_acknowledge_seconds INT,
    time_to_resolve_seconds     INT
);

SELECT create_hypertable('alerts', 'time',
    chunk_time_interval => INTERVAL '7 days'
);

CREATE INDEX idx_alerts_patient ON alerts(patient_id, time DESC);
CREATE INDEX idx_alerts_active ON alerts(status, severity, time DESC)
    WHERE status IN ('active', 'escalated');

-- Alert analytics continuous aggregate
CREATE MATERIALIZED VIEW alert_analytics_daily
WITH (timescaledb.continuous) AS
SELECT
    time_bucket('1 day', time) AS bucket,
    patient_id,
    severity,

    COUNT(*) AS alert_count,
    COUNT(*) FILTER (WHERE status = 'false_positive') AS false_positive_count,
    AVG(time_to_acknowledge_seconds) AS avg_ack_time_seconds,
    AVG(time_to_resolve_seconds) AS avg_resolve_time_seconds,
    MAX(ai_risk_score) AS max_risk_score

FROM alerts
GROUP BY bucket, patient_id, severity
WITH NO DATA;

SELECT add_continuous_aggregate_policy('alert_analytics_daily',
    start_offset    => INTERVAL '3 days',
    end_offset      => INTERVAL '1 day',
    schedule_interval => INTERVAL '1 hour'
);

-- Compress alerts older than 90 days
ALTER TABLE alerts SET (
    timescaledb.compress,
    timescaledb.compress_segmentby = 'patient_id',
    timescaledb.compress_orderby = 'time DESC'
);
SELECT add_compression_policy('alerts', INTERVAL '90 days');
```

### AI/ML Predictions Hypertable

```sql
-- =============================================================================
-- PATIENT BASELINES: Standard PostgreSQL (computed periodically, not high volume)
-- =============================================================================
CREATE TABLE patient_baselines (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    patient_id          UUID NOT NULL REFERENCES patients(id),
    observation_type    VARCHAR(50) NOT NULL,
    loinc_code          VARCHAR(20) NOT NULL,
    baseline_mean       NUMERIC(10,4) NOT NULL,
    baseline_stddev     NUMERIC(10,4) NOT NULL,
    baseline_median     NUMERIC(10,4),
    baseline_p5         NUMERIC(10,4),
    baseline_p95        NUMERIC(10,4),
    sample_count        INT NOT NULL,
    window_start        TIMESTAMPTZ NOT NULL,
    window_end          TIMESTAMPTZ NOT NULL,
    model_version       VARCHAR(50) NOT NULL,
    confidence_score    NUMERIC(3,2),
    computed_at         TIMESTAMPTZ NOT NULL DEFAULT now(),
    expires_at          TIMESTAMPTZ,
    UNIQUE (patient_id, observation_type, computed_at)
);

-- =============================================================================
-- DETERIORATION PREDICTIONS: Hypertable for ML prediction tracking
-- =============================================================================
CREATE TABLE deterioration_predictions (
    time                TIMESTAMPTZ NOT NULL,           -- predicted_at
    id                  UUID NOT NULL DEFAULT gen_random_uuid(),
    patient_id          UUID NOT NULL,
    model_name          VARCHAR(100) NOT NULL,
    model_version       VARCHAR(50) NOT NULL,
    prediction_type     VARCHAR(50) NOT NULL,
    probability         NUMERIC(5,4) NOT NULL,
    horizon_hours       INT NOT NULL,
    contributing_factors TEXT[],
    explanation_text    TEXT,
    outcome_verified    BOOLEAN,
    outcome_actual      BOOLEAN,
    outcome_verified_at TIMESTAMPTZ
);

SELECT create_hypertable('deterioration_predictions', 'time',
    chunk_time_interval => INTERVAL '7 days'
);

CREATE INDEX idx_predictions_patient ON deterioration_predictions(patient_id, time DESC);
CREATE INDEX idx_predictions_high_risk ON deterioration_predictions(probability DESC, time DESC)
    WHERE probability > 0.5;

-- Model performance tracking via continuous aggregate
CREATE MATERIALIZED VIEW model_performance_weekly
WITH (timescaledb.continuous) AS
SELECT
    time_bucket('1 week', time) AS bucket,
    model_name,
    model_version,
    prediction_type,

    COUNT(*) AS total_predictions,
    COUNT(*) FILTER (WHERE outcome_verified) AS verified_predictions,
    COUNT(*) FILTER (WHERE outcome_verified AND outcome_actual AND probability > 0.5) AS true_positives,
    COUNT(*) FILTER (WHERE outcome_verified AND NOT outcome_actual AND probability > 0.5) AS false_positives,
    COUNT(*) FILTER (WHERE outcome_verified AND outcome_actual AND probability <= 0.5) AS false_negatives,
    COUNT(*) FILTER (WHERE outcome_verified AND NOT outcome_actual AND probability <= 0.5) AS true_negatives,

    AVG(probability) AS avg_predicted_probability,
    AVG(CASE WHEN outcome_actual THEN probability END) AS avg_prob_for_true_outcomes

FROM deterioration_predictions
GROUP BY bucket, model_name, model_version, prediction_type
WITH NO DATA;

SELECT add_continuous_aggregate_policy('model_performance_weekly',
    start_offset    => INTERVAL '2 weeks',
    end_offset      => INTERVAL '1 week',
    schedule_interval => INTERVAL '1 day'
);
```

### Billing (Standard PostgreSQL)

```sql
-- =============================================================================
-- BILLING: Standard PostgreSQL tables — precision is paramount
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
    is_99457_eligible   BOOLEAN GENERATED ALWAYS AS (clinical_time_minutes >= 20) STORED,
    additional_time_increments INT GENERATED ALWAYS AS (
        GREATEST(0, (clinical_time_minutes - 20) / 20)
    ) STORED,
    setup_billed        BOOLEAN NOT NULL DEFAULT false,
    billing_status      VARCHAR(20) NOT NULL DEFAULT 'tracking',
    billing_provider_id UUID REFERENCES providers(id),
    claim_id            VARCHAR(100),
    submitted_at        TIMESTAMPTZ,
    paid_at             TIMESTAMPTZ,
    paid_amount         NUMERIC(10,2),
    denial_reason       VARCHAR(500),
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (programme_enrolment_id, period_start)
);

-- Transmission days can be DERIVED from the observations hypertable
-- This view replaces a separate transmission_days table
CREATE VIEW transmission_days_computed AS
SELECT
    pe.id AS programme_enrolment_id,
    bp.id AS billing_period_id,
    o.bucket AS transmission_date,
    o.reading_count AS observation_count
FROM observations_daily o
JOIN programme_enrolments pe ON pe.patient_id = o.patient_id
    AND pe.status = 'active'
JOIN billing_periods bp ON bp.programme_enrolment_id = pe.id
    AND o.bucket >= bp.period_start
    AND o.bucket < bp.period_end
WHERE o.reading_count > 0;

-- Clinical time entries remain relational (manual data entry, not high volume)
CREATE TABLE clinical_time_entries (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    billing_period_id   UUID NOT NULL REFERENCES billing_periods(id),
    provider_id         UUID NOT NULL REFERENCES providers(id),
    patient_id          UUID NOT NULL REFERENCES patients(id),
    activity_type       VARCHAR(50) NOT NULL,
    duration_minutes    INT NOT NULL CHECK (duration_minutes > 0),
    description         TEXT,
    is_interactive      BOOLEAN NOT NULL DEFAULT false,
    started_at          TIMESTAMPTZ NOT NULL,
    ended_at            TIMESTAMPTZ NOT NULL,
    em_service_on_date  BOOLEAN NOT NULL DEFAULT false,
    is_billable         BOOLEAN GENERATED ALWAYS AS (
        NOT em_service_on_date AND duration_minutes > 0
    ) STORED,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### Audit Trail Hypertable

```sql
-- =============================================================================
-- AUDIT LOG: Hypertable for HIPAA-compliant access logging
-- High volume (every PHI access), time-series access pattern
-- =============================================================================
CREATE TABLE audit_log (
    time                TIMESTAMPTZ NOT NULL DEFAULT now(),
    id                  BIGINT GENERATED ALWAYS AS IDENTITY,
    user_id             UUID,
    user_type           VARCHAR(20) NOT NULL,
    patient_id          UUID,
    action              VARCHAR(20) NOT NULL,
    resource_type       VARCHAR(50) NOT NULL,
    resource_id         UUID,
    description         TEXT,
    ip_address          INET,
    user_agent          VARCHAR(500),
    old_values          JSONB,
    new_values          JSONB
);

SELECT create_hypertable('audit_log', 'time',
    chunk_time_interval => INTERVAL '1 day'
);

CREATE INDEX idx_audit_patient ON audit_log(patient_id, time DESC);
CREATE INDEX idx_audit_user ON audit_log(user_id, time DESC);

-- Compress audit logs after 90 days (still queryable)
ALTER TABLE audit_log SET (
    timescaledb.compress,
    timescaledb.compress_segmentby = 'user_type, action',
    timescaledb.compress_orderby = 'time DESC'
);
SELECT add_compression_policy('audit_log', INTERVAL '90 days');

-- Retain audit logs for 7 years (HIPAA minimum is 6)
SELECT add_retention_policy('audit_log', INTERVAL '7 years');
```

### Care Plans and Tasks (Standard PostgreSQL)

```sql
-- Care plans and tasks are low-volume relational data
-- Same structure as Suggestion 1 — omitted for brevity
-- See Suggestion 1 for complete care_plans, care_plan_goals, and tasks schemas
```

---

## Key TimescaleDB Features Used

### 1. Automatic Partitioning (Hypertables)

The observations table is automatically partitioned into daily chunks. When a query requests data for a specific patient over the last 7 days, TimescaleDB only scans 7 chunks instead of the entire table. This is the same optimization as PostgreSQL declarative partitioning, but managed automatically with no operational overhead.

### 2. Native Compression

Historical observation data is compressed automatically after 7 days. TimescaleDB's column-oriented compression achieves 90-95% reduction for time-series data. A year of CGM data for 10,000 patients (approximately 10.5 billion readings) compressed from ~2 TB to ~100-200 GB. Compressed data remains fully queryable with standard SQL.

### 3. Continuous Aggregates

The hierarchical cascade of hourly, daily, and weekly continuous aggregates eliminates the need for application-level aggregation code or manual materialized view refresh. Dashboard queries for "show 90-day blood pressure trend" hit the daily aggregate instead of scanning 90 days of raw data.

### 4. Data Retention Policies

Automated policies drop raw observation chunks older than 3 years while the continuous aggregates (daily, weekly) are retained for 10+ years. This provides both the regulatory compliance of long-term retention and the cost management of automated data lifecycle.

### 5. Hyperfunctions

TimescaleDB includes specialised analytics functions:

```sql
-- Last known reading for each patient (efficient with hypertable indexes)
SELECT DISTINCT ON (patient_id)
    patient_id,
    time,
    observation_type,
    value_numeric
FROM observations
WHERE observation_type = 'blood_pressure'
ORDER BY patient_id, time DESC;

-- Time-weighted average (for unevenly-spaced readings)
SELECT
    patient_id,
    time_bucket('1 day', time) AS day,
    time_weight('Linear', time, systolic) AS tw_systolic,
    average(time_weight('Linear', time, systolic)) AS avg_systolic_time_weighted
FROM observations
WHERE observation_type = 'blood_pressure'
  AND patient_id = $1
  AND time > now() - interval '30 days'
GROUP BY patient_id, day
ORDER BY day;

-- Approximate percentile (faster than exact for dashboards)
SELECT
    patient_id,
    time_bucket('1 week', time) AS week,
    approx_percentile(0.5, percentile_agg(systolic)) AS systolic_p50,
    approx_percentile(0.95, percentile_agg(systolic)) AS systolic_p95
FROM observations
WHERE observation_type = 'blood_pressure'
  AND patient_id = $1
  AND time > now() - interval '90 days'
GROUP BY patient_id, week
ORDER BY week;

-- Gap detection: find periods without readings
SELECT
    patient_id,
    time,
    time - LAG(time) OVER (PARTITION BY patient_id ORDER BY time) AS gap
FROM observations
WHERE patient_id = $1
  AND observation_type = 'blood_pressure'
  AND time > now() - interval '30 days'
HAVING time - LAG(time) OVER (PARTITION BY patient_id ORDER BY time) > interval '48 hours';
```

---

## Example Clinical Queries

### Dashboard: Patient Summary with Latest Vitals

```sql
-- Efficient with hypertable indexes — scans only recent chunks
SELECT
    p.id, p.mrn, p.first_name, p.last_name, p.risk_tier,
    latest_bp.systolic AS latest_systolic,
    latest_bp.diastolic AS latest_diastolic,
    latest_bp.time AS last_bp_at,
    latest_hr.value_numeric AS latest_heart_rate,
    latest_hr.time AS last_hr_at,
    latest_glucose.glucose_mg_dl AS latest_glucose,
    latest_glucose.time AS last_glucose_at,
    daily.reading_count AS readings_today
FROM patients p
LEFT JOIN LATERAL (
    SELECT systolic, diastolic, time
    FROM observations
    WHERE patient_id = p.id AND observation_type = 'blood_pressure'
    ORDER BY time DESC LIMIT 1
) latest_bp ON true
LEFT JOIN LATERAL (
    SELECT value_numeric, time
    FROM observations
    WHERE patient_id = p.id AND observation_type = 'heart_rate'
    ORDER BY time DESC LIMIT 1
) latest_hr ON true
LEFT JOIN LATERAL (
    SELECT glucose_mg_dl, time
    FROM observations
    WHERE patient_id = p.id AND observation_type IN ('blood_glucose', 'cgm_glucose')
    ORDER BY time DESC LIMIT 1
) latest_glucose ON true
LEFT JOIN observations_daily daily ON daily.patient_id = p.id
    AND daily.bucket = date_trunc('day', now())
WHERE p.organization_id = $1 AND p.status = 'active'
ORDER BY p.risk_score DESC NULLS LAST;
```

### Billing: Transmission Day Count from Continuous Aggregate

```sql
-- Count distinct days with readings (for CPT 99454 eligibility)
-- Uses the daily continuous aggregate — fast even for large patient panels
SELECT
    patient_id,
    COUNT(*) AS transmission_days
FROM observations_daily
WHERE patient_id = $1
  AND bucket >= $2  -- period_start
  AND bucket < $3   -- period_end
  AND reading_count > 0
GROUP BY patient_id;
```

### AI: Feature Extraction for Deterioration Model

```sql
-- Extract multi-signal features for ML model input
-- Hourly aggregates provide pre-computed statistics
SELECT
    oh.patient_id,
    oh.observation_type,
    oh.bucket,
    oh.value_avg,
    oh.value_min,
    oh.value_max,
    oh.reading_count,
    -- Derive variability from hourly aggregates
    oh.value_max - oh.value_min AS value_range
FROM observations_hourly oh
WHERE oh.patient_id = $1
  AND oh.bucket > now() - interval '48 hours'
ORDER BY oh.observation_type, oh.bucket;
```

---

## Pros

1. **Purpose-built for the dominant data type**: Observations constitute 95%+ of the data volume in an RPM platform. Using a storage engine optimised for time-series data directly addresses the primary performance bottleneck. Hypertable chunk pruning, compression, and continuous aggregates are not workarounds — they are first-class features designed exactly for this access pattern.

2. **Automatic compression with 90-95% storage reduction**: A platform monitoring 50,000 patients with CGM (readings every 5 minutes) generates approximately 5.3 billion observations per year. Uncompressed, this requires approximately 1-2 TB of storage. With TimescaleDB compression (applied automatically after 7 days), this drops to 100-200 GB. Over a 7-year HIPAA retention period, this is the difference between 7-14 TB and 700 GB-1.4 TB.

3. **Continuous aggregates eliminate aggregation code**: The hourly, daily, and weekly continuous aggregates refresh automatically as new data arrives. Dashboard developers query pre-computed aggregates instead of writing complex window functions over raw data. This eliminates an entire class of bugs (aggregation logic errors) and performance problems (full-table scans for trend charts).

4. **No polyglot persistence**: Unlike architectures that pair PostgreSQL with InfluxDB (for time-series) or MongoDB (for documents), TimescaleDB is a PostgreSQL extension. Foreign keys from observations to patients work. JOINs across hypertables and regular tables work. pgcrypto, pgAudit, row-level security — all work. One database to back up, monitor, secure, and scale.

5. **Automatic data lifecycle management**: Retention policies and compression policies handle data lifecycle automatically. Raw observations expire after 3 years; daily aggregates persist for 10+ years; audit logs retain for 7 years. No cron jobs, no manual partition management, no archive scripts.

6. **Billing can be derived, not separately tracked**: The transmission_days_computed view derives billing-eligible days directly from the observations_daily continuous aggregate. This eliminates data duplication and the risk of the billing record diverging from actual observation data.

7. **Native Grafana integration**: TimescaleDB has first-class Grafana support. Clinical dashboards with trend charts, alert frequency histograms, and population health panels can be built directly against continuous aggregates without an intermediate analytics layer.

8. **Full SQL compatibility**: All PostgreSQL SQL features work: window functions, CTEs, lateral joins, JSON operators, full-text search. The application layer does not need to learn a new query language (unlike InfluxDB's Flux or InfluxQL).

---

## Cons

1. **TimescaleDB extension dependency**: TimescaleDB is not included in vanilla PostgreSQL. It must be installed as an extension, which means managed PostgreSQL services (AWS RDS, GCP Cloud SQL) may not support it. AWS does not offer TimescaleDB on RDS; self-hosted PostgreSQL, Timescale Cloud, or compatible managed services (Aiven) are required. This limits deployment options for organisations that mandate managed database services.

2. **Hypertable limitations**: Hypertables do not support foreign key constraints from the hypertable to other tables. The observations.patient_id cannot have a database-enforced foreign key to patients.id. Referential integrity must be enforced at the application layer. This is a significant compromise for a healthcare platform where data integrity is paramount.

3. **Compressed data is read-only**: Once a chunk is compressed, individual rows cannot be updated or deleted. To amend an observation older than 7 days (the compression threshold), the chunk must be decompressed, the row updated, and the chunk recompressed. This adds latency to correction workflows. Mitigation: use append-only patterns (insert amendments as new rows with a reference to the original) instead of in-place updates.

4. **Learning curve for continuous aggregates**: Continuous aggregates have specific limitations: not all PostgreSQL functions are supported, some aggregate functions require the timescaledb_toolkit extension, and hierarchical aggregates (weekly from daily from hourly) have ordering requirements. Developers unfamiliar with TimescaleDB may struggle with these constraints.

5. **Backup and restore complexity**: TimescaleDB backups require TimescaleDB-aware tooling. Standard pg_dump works but is slow for large hypertables. The recommended approach is pgBackRest with continuous WAL archiving, but restore of a multi-TB database with compressed chunks takes longer than vanilla PostgreSQL.

6. **Cost considerations**: Timescale Cloud pricing is higher than vanilla PostgreSQL managed services. Self-hosted TimescaleDB requires PostgreSQL administration expertise plus TimescaleDB-specific knowledge (chunk management, compression tuning, continuous aggregate debugging). The total cost of ownership may exceed a vanilla PostgreSQL deployment for organisations without time-series database experience.

7. **Alert evaluation still requires application logic**: TimescaleDB does not include a built-in streaming alert engine. While continuous aggregates can pre-compute statistics that simplify alert threshold evaluation, the actual alert triggering logic still runs in the application layer. For real-time alerts (e.g., critical blood pressure spike), the application must evaluate rules as observations arrive, not wait for continuous aggregate refresh.

---

## Migration and Scaling Considerations

### Migrating from Vanilla PostgreSQL (Suggestion 1)

1. **Install TimescaleDB extension** (no data migration required for existing tables)
2. **Convert observations table**: Use `create_hypertable()` on the existing partitioned table. TimescaleDB can migrate existing partitions to chunks.
3. **Create continuous aggregates**: Build hourly, daily, weekly aggregates. Initial materialisation may take hours for large datasets.
4. **Enable compression**: Set compression policy on observations. Historical chunks compress in the background.
5. **Update queries**: Modify dashboard queries to use continuous aggregates instead of raw table scans.
6. **Remove manual partitioning**: pg_partman is no longer needed; TimescaleDB manages chunks automatically.

### Scaling Architecture

| Patient Count | Architecture |
|--------------|-------------|
| < 10,000 | Single PostgreSQL + TimescaleDB, 32 GB RAM, NVMe SSD |
| 10,000 - 50,000 | Same + read replica, continuous aggregates for all dashboards |
| 50,000 - 200,000 | TimescaleDB multi-node (distributed hypertables), dedicated analytics replica |
| > 200,000 | Timescale Cloud Enterprise or self-managed multi-node with access nodes |

### Multi-Node TimescaleDB (for Large Deployments)

```sql
-- Distributed hypertable across multiple data nodes
-- Each data node stores a subset of chunks
SELECT add_data_node('dn1', host => 'tsdb-data-1.internal');
SELECT add_data_node('dn2', host => 'tsdb-data-2.internal');
SELECT add_data_node('dn3', host => 'tsdb-data-3.internal');

-- Create distributed hypertable
SELECT create_distributed_hypertable('observations', 'time', 'patient_id',
    data_nodes => '{"dn1", "dn2", "dn3"}'
);
```

### Compression Tuning

```sql
-- Monitor compression effectiveness
SELECT
    hypertable_name,
    chunk_name,
    before_compression_total_bytes,
    after_compression_total_bytes,
    (1 - after_compression_total_bytes::float / before_compression_total_bytes) * 100 AS compression_ratio_pct
FROM timescaledb_information.compressed_chunk_stats
WHERE hypertable_name = 'observations'
ORDER BY after_compression_total_bytes DESC
LIMIT 20;

-- Adjust segmentby for better compression
-- Segment by patient_id gives good compression because readings from
-- the same patient have similar values and predictable patterns
ALTER TABLE observations SET (
    timescaledb.compress_segmentby = 'patient_id, observation_type',
    timescaledb.compress_orderby = 'time DESC',
    timescaledb.compress_chunk_time_interval = '1 day'
);
```

### Disaster Recovery

- **WAL archiving**: Continuous WAL archiving to S3-compatible storage via pgBackRest
- **Point-in-time recovery**: Supports PITR to any point within the WAL retention window
- **Streaming replication**: At least one synchronous standby for zero data loss
- **Cross-region**: Asynchronous standby in a second region for disaster recovery
- **RTO/RPO targets**: RPO < 1 minute (synchronous standby), RTO < 30 minutes (standby promotion)

### Technology Recommendations

| Concern | Recommendation |
|---------|---------------|
| Database | PostgreSQL 16+ with TimescaleDB 2.x |
| Hosting | Timescale Cloud (managed) or self-hosted (control) |
| Compression | Automatic after 7 days, segmented by patient_id + observation_type |
| Continuous Aggregates | Hourly (clinical), Daily (billing/trends), Weekly (analytics) |
| Retention | Raw: 3 years, Daily agg: 10 years, Weekly agg: indefinite, Audit: 7 years |
| Backup | pgBackRest with continuous WAL archiving, daily base backups |
| Monitoring | Prometheus + Grafana with TimescaleDB dashboards |
| Encryption | pgcrypto for PHI, TLS 1.3 in transit, volume encryption at rest |
| Alert Engine | Application-layer evaluation on observation insert, aided by continuous aggregates |
| Visualization | Grafana (native TimescaleDB data source) |

This model is the strongest choice for platforms expecting significant observation volume — particularly those supporting continuous glucose monitoring, ECG patches, or other high-frequency device types. The automatic compression, continuous aggregates, and data lifecycle management directly address the operational challenges that make vanilla PostgreSQL difficult to scale for time-series workloads. The trade-off is the TimescaleDB extension dependency and the loss of foreign key constraints on hypertables, which must be carefully weighed against the performance and storage benefits.
