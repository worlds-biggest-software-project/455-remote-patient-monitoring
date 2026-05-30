# Data Model Suggestion 2: Event-Sourced / CQRS Model

## Overview

This model applies Event Sourcing and Command Query Responsibility Segregation (CQRS) to the remote patient monitoring domain. Every state change in the system — a device reading arriving, a nurse acknowledging an alert, a billing period being submitted — is captured as an immutable event in an append-only event store. The current state of any entity is derived by replaying its event stream. Separate read-model projections are optimized for the specific query patterns of each consumer: the care team dashboard, the billing engine, the AI analytics pipeline, and the FHIR integration layer.

This architecture is particularly well-suited to healthcare because it provides a **complete, immutable audit trail by construction** — there is no need for a separate audit log because the event store *is* the audit trail. Clinical events can never be lost or silently overwritten. The CQRS separation also addresses a fundamental tension in RPM systems: device data arrives at high frequency (writes), while care teams need complex dashboards (reads), billing needs monthly aggregations, and AI needs time-windowed feature sets. Each concern gets its own optimized read model.

The approach draws from proven patterns in financial services (where event sourcing is standard for regulatory compliance) and from healthcare-specific research on resolving perspective conflicts in clinical information systems — where billing, safety, compliance, and clinical workflow stakeholders all need different views of the same underlying events.

---

## Technology Stack

| Component | Technology | Rationale |
|-----------|-----------|-----------|
| Event Store | PostgreSQL (append-only tables) or EventStoreDB | PostgreSQL for teams wanting a single database; EventStoreDB for purpose-built event streaming |
| Read Model Database | PostgreSQL | Relational projections for dashboards, billing, FHIR |
| Message Broker | Apache Kafka or NATS JetStream | Durable event distribution to projection builders |
| Cache Layer | Redis | Materialized view caching for dashboard performance |
| Search | Elasticsearch (optional) | Full-text search over patient records and notes |
| Application Framework | Domain-driven design with aggregate roots | Bounded contexts for clinical, billing, device, engagement |

---

## Event Store Schema

### Core Event Store Tables

```sql
-- =============================================================================
-- EVENT STORE: The single source of truth — all state changes as events
-- =============================================================================
CREATE TABLE events (
    -- Event identity
    event_id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    sequence_number     BIGSERIAL NOT NULL,             -- Global ordering

    -- Stream identity (aggregate)
    stream_id           UUID NOT NULL,                  -- Aggregate root ID
    stream_type         VARCHAR(50) NOT NULL,           -- Aggregate type name
    stream_version      INT NOT NULL,                   -- Per-stream sequence number

    -- Event data
    event_type          VARCHAR(100) NOT NULL,          -- e.g., 'ObservationRecorded'
    event_data          JSONB NOT NULL,                 -- Serialized event payload
    event_metadata      JSONB NOT NULL DEFAULT '{}',    -- Correlation IDs, causation, user info

    -- Timing
    occurred_at         TIMESTAMPTZ NOT NULL,           -- When the event happened in the domain
    recorded_at         TIMESTAMPTZ NOT NULL DEFAULT now(), -- When it was persisted

    -- Optimistic concurrency control
    UNIQUE (stream_id, stream_version)
);

-- Global ordering index for projections to process events in order
CREATE INDEX idx_events_sequence ON events(sequence_number);

-- Stream replay: load all events for an aggregate
CREATE INDEX idx_events_stream ON events(stream_id, stream_version);

-- Event type queries: useful for rebuilding specific projections
CREATE INDEX idx_events_type ON events(event_type, sequence_number);

-- Time-based queries for analytics and debugging
CREATE INDEX idx_events_occurred ON events(occurred_at);

-- Partition by month for retention and performance
-- CREATE TABLE events (...) PARTITION BY RANGE (recorded_at);

-- =============================================================================
-- SNAPSHOTS: Periodic aggregate state snapshots to avoid replaying all events
-- =============================================================================
CREATE TABLE snapshots (
    stream_id           UUID NOT NULL,
    stream_type         VARCHAR(50) NOT NULL,
    stream_version      INT NOT NULL,
    snapshot_data       JSONB NOT NULL,                 -- Serialized aggregate state
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (stream_id, stream_version)
);

-- =============================================================================
-- PROJECTION CHECKPOINTS: Track which events each projection has processed
-- =============================================================================
CREATE TABLE projection_checkpoints (
    projection_name     VARCHAR(100) PRIMARY KEY,
    last_sequence_number BIGINT NOT NULL DEFAULT 0,
    last_processed_at   TIMESTAMPTZ NOT NULL DEFAULT now(),
    status              VARCHAR(20) NOT NULL DEFAULT 'running' CHECK (status IN (
                            'running', 'paused', 'rebuilding', 'error'
                        )),
    error_message       TEXT,
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- =============================================================================
-- IDEMPOTENCY KEYS: Prevent duplicate command processing
-- =============================================================================
CREATE TABLE idempotency_keys (
    idempotency_key     VARCHAR(255) PRIMARY KEY,
    stream_id           UUID NOT NULL,
    event_id            UUID NOT NULL REFERENCES events(event_id),
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- TTL-based cleanup: keys older than 7 days can be pruned
CREATE INDEX idx_idempotency_created ON idempotency_keys(created_at);
```

---

## Bounded Contexts and Aggregate Roots

The domain is divided into bounded contexts, each with its own aggregate roots that own specific event streams.

### 1. Patient Management Context

**Aggregates**: Patient, CareTeam

### 2. Device Context

**Aggregates**: PatientDevice

### 3. Clinical Monitoring Context

**Aggregates**: PatientMonitoringSession (per patient, continuous), AlertEvaluation

### 4. Billing Context

**Aggregates**: BillingPeriod

### 5. Care Planning Context

**Aggregates**: CarePlan, Task

### 6. Engagement Context

**Aggregates**: PatientEngagement

---

## Event Type Catalogue

### Patient Management Events

```
PatientRegistered
    { patient_id, organization_id, mrn, first_name, last_name,
      date_of_birth, gender, enrollment_date }

PatientDemographicsUpdated
    { patient_id, changed_fields: { field_name: { old, new } } }

PatientDiagnosisAdded
    { patient_id, icd10_code, description, is_primary, diagnosed_date }

PatientDiagnosisResolved
    { patient_id, diagnosis_id, resolved_date }

PatientEnrolledInProgramme
    { patient_id, programme_id, programme_type, enrolled_date }

PatientDisenrolledFromProgramme
    { patient_id, programme_id, reason, disenrolled_date }

PatientRiskScoreUpdated
    { patient_id, old_score, new_score, risk_tier, model_version,
      contributing_factors }

PatientStatusChanged
    { patient_id, old_status, new_status, reason }
```

### Device Events

```
DeviceAssignedToPatient
    { patient_device_id, patient_id, device_type_id, serial_number,
      mac_address, assigned_date }

DeviceSynced
    { patient_device_id, sync_timestamp, battery_level,
      firmware_version, observation_count }

DeviceStatusChanged
    { patient_device_id, old_status, new_status, reason }

DeviceReturnedByPatient
    { patient_device_id, returned_date, condition }

DeviceBatteryLow
    { patient_device_id, battery_level, threshold }

DeviceFirmwareUpdated
    { patient_device_id, old_version, new_version }
```

### Clinical Observation Events

```
ObservationRecorded
    { observation_id, patient_id, patient_device_id, loinc_code,
      observation_type, effective_at, data_source,
      values: {
          -- For single-value observations:
          value_numeric, value_unit,
          -- For blood pressure:
          systolic, diastolic, mean_arterial_pressure,
          -- For CGM:
          glucose_value, trend_arrow,
      },
      data_quality_score, is_motion_artifact }

ObservationAmended
    { observation_id, original_values, amended_values, reason,
      amended_by }

ObservationMarkedErroneous
    { observation_id, reason, marked_by }

ObservationInterpretationSet
    { observation_id, interpretation_code, reference_range_low,
      reference_range_high }

BatchObservationsReceived
    { patient_id, patient_device_id, observation_type,
      count, time_range_start, time_range_end,
      observations: [ { effective_at, value_numeric, value_unit } ] }
```

### Alert Events

```
AlertRuleCreated
    { rule_id, organization_id, programme_id, patient_id,
      observation_type, threshold_type, threshold_config, severity }

AlertRuleUpdated
    { rule_id, changed_fields }

AlertRuleDeactivated
    { rule_id, reason, deactivated_by }

AlertTriggered
    { alert_id, alert_rule_id, patient_id, observation_id,
      severity, title, trigger_value, threshold_value,
      ai_risk_score, ai_recommendation }

AlertAcknowledged
    { alert_id, acknowledged_by, acknowledged_at, notes }

AlertEscalated
    { alert_id, escalated_to, escalation_reason, auto_escalated }

AlertResolved
    { alert_id, resolved_by, resolved_at, resolution_notes,
      marked_as_false_positive }

AlertSuppressed
    { alert_id, suppressed_by, reason, suppress_until }
```

### Baseline and Prediction Events

```
PatientBaselineComputed
    { patient_id, observation_type, loinc_code, baseline_mean,
      baseline_stddev, baseline_median, baseline_p5, baseline_p95,
      sample_count, window_start, window_end, model_version }

DeteriorationPredictionGenerated
    { prediction_id, patient_id, model_name, model_version,
      prediction_type, probability, horizon_hours,
      contributing_factors, explanation_text }

PredictionOutcomeRecorded
    { prediction_id, outcome_actual, verified_at, verifier_notes }
```

### Billing Events

```
BillingPeriodOpened
    { billing_period_id, programme_enrolment_id, patient_id,
      period_start, period_end }

TransmissionDayRecorded
    { billing_period_id, transmission_date, observation_count,
      device_types_used }

ClinicalTimeLogged
    { time_entry_id, billing_period_id, provider_id, patient_id,
      activity_type, duration_minutes, is_interactive,
      started_at, ended_at, description }

ClinicalTimeExcluded
    { time_entry_id, reason }  -- e.g., E/M service on same date

BillingThresholdReached
    { billing_period_id, cpt_code, threshold_type,
      current_value, required_value }
    -- Emitted when 99454 (16 days), 99457 (20 min), 99458 (each 20 min) met

BillingPeriodSubmitted
    { billing_period_id, claim_id, cpt_codes_billed,
      billing_provider_npi, submitted_at }

BillingClaimPaid
    { billing_period_id, claim_id, paid_amount, paid_at }

BillingClaimDenied
    { billing_period_id, claim_id, denial_reason, denied_at }

BillingClaimAppealed
    { billing_period_id, claim_id, appeal_reason, appealed_at }
```

### Care Plan Events

```
CarePlanCreated
    { care_plan_id, patient_id, programme_enrolment_id,
      template_name, title, description, start_date, created_by }

CarePlanGoalAdded
    { care_plan_id, goal_id, description, observation_type,
      target_value, target_unit, target_operator, due_date }

CarePlanGoalAchieved
    { care_plan_id, goal_id, achieved_date }

CarePlanStatusChanged
    { care_plan_id, old_status, new_status, reason, changed_by }

TaskCreated
    { task_id, patient_id, alert_id, care_plan_id, assigned_to,
      assigned_by, title, task_type, priority, due_at }

TaskStatusChanged
    { task_id, old_status, new_status, changed_by }

TaskCompleted
    { task_id, completed_by, completed_at, completion_notes,
      duration_minutes }

TaskReassigned
    { task_id, old_assignee, new_assignee, reason }
```

### FHIR Integration Events

```
FhirResourceExported
    { sync_id, organization_id, patient_id, resource_type,
      fhir_resource_id, local_resource_id, direction, status }

FhirSyncFailed
    { sync_id, resource_type, error_message, retry_count }

EhrProgressNoteGenerated
    { note_id, patient_id, billing_period_id, narrative,
      model_version }

EhrProgressNoteApproved
    { note_id, approved_by, edits_made }

EhrProgressNotePushed
    { note_id, fhir_document_id, pushed_at }
```

### Patient Engagement Events

```
PatientMessageSent
    { message_id, patient_id, sender_type, sender_id,
      message_type, subject, body }

PatientMessageRead
    { message_id, read_at }

EducationContentAssigned
    { assignment_id, patient_id, content_id, assigned_by }

EducationContentViewed
    { assignment_id, viewed_at }

EducationContentCompleted
    { assignment_id, completed_at, quiz_score }

PatientReminderSent
    { reminder_id, patient_id, reminder_type, channel, sent_at }
```

---

## Read Model Projections

Each projection subscribes to the event stream, processes relevant events, and maintains a denormalized read model optimized for its specific query patterns.

### 1. Care Team Dashboard Projection

```sql
-- =============================================================================
-- Optimized for: "Show me my patients, their latest vitals, active alerts"
-- =============================================================================

CREATE TABLE rm_patient_summary (
    patient_id          UUID PRIMARY KEY,
    organization_id     UUID NOT NULL,
    mrn                 VARCHAR(50) NOT NULL,
    full_name           VARCHAR(200) NOT NULL,
    date_of_birth       DATE NOT NULL,
    gender              VARCHAR(20) NOT NULL,
    status              VARCHAR(20) NOT NULL,
    risk_score          NUMERIC(5,2),
    risk_tier           VARCHAR(20),
    primary_diagnosis   VARCHAR(500),
    active_programme    VARCHAR(10),
    care_team_lead      VARCHAR(200),

    -- Latest vital signs (denormalized for dashboard speed)
    latest_bp_systolic  NUMERIC(6,2),
    latest_bp_diastolic NUMERIC(6,2),
    latest_bp_at        TIMESTAMPTZ,
    latest_hr           NUMERIC(6,2),
    latest_hr_at        TIMESTAMPTZ,
    latest_spo2         NUMERIC(6,2),
    latest_spo2_at      TIMESTAMPTZ,
    latest_weight       NUMERIC(8,2),
    latest_weight_at    TIMESTAMPTZ,
    latest_glucose      NUMERIC(8,2),
    latest_glucose_at   TIMESTAMPTZ,
    latest_temp         NUMERIC(5,2),
    latest_temp_at      TIMESTAMPTZ,

    -- Alert summary
    active_alert_count  INT NOT NULL DEFAULT 0,
    highest_alert_severity VARCHAR(20),
    last_alert_at       TIMESTAMPTZ,

    -- Engagement
    last_reading_at     TIMESTAMPTZ,
    days_since_reading  INT,
    reading_adherence_7d NUMERIC(5,2),  -- % of expected readings received in last 7 days
    last_contact_at     TIMESTAMPTZ,

    -- Billing
    current_month_transmission_days INT DEFAULT 0,
    current_month_clinical_minutes  INT DEFAULT 0,

    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_rm_patient_org ON rm_patient_summary(organization_id, status);
CREATE INDEX idx_rm_patient_risk ON rm_patient_summary(risk_tier, risk_score DESC)
    WHERE status = 'active';
CREATE INDEX idx_rm_patient_alerts ON rm_patient_summary(active_alert_count DESC)
    WHERE active_alert_count > 0;
CREATE INDEX idx_rm_patient_adherence ON rm_patient_summary(reading_adherence_7d)
    WHERE status = 'active';
```

**Projection Logic** (pseudocode):

```python
class PatientSummaryProjection:
    """
    Subscribes to: PatientRegistered, PatientDemographicsUpdated,
    PatientRiskScoreUpdated, ObservationRecorded, AlertTriggered,
    AlertResolved, TransmissionDayRecorded, ClinicalTimeLogged
    """

    def handle_ObservationRecorded(self, event):
        patient_id = event.data['patient_id']
        obs_type = event.data['observation_type']

        # Update latest vital sign columns
        if obs_type == 'blood_pressure':
            update rm_patient_summary SET
                latest_bp_systolic = event.data.values.systolic,
                latest_bp_diastolic = event.data.values.diastolic,
                latest_bp_at = event.data.effective_at,
                last_reading_at = event.data.effective_at,
                days_since_reading = 0
            WHERE patient_id = patient_id

        elif obs_type == 'heart_rate':
            update rm_patient_summary SET
                latest_hr = event.data.values.value_numeric,
                latest_hr_at = event.data.effective_at,
                ...

    def handle_AlertTriggered(self, event):
        # Increment alert count, update severity
        update rm_patient_summary SET
            active_alert_count = active_alert_count + 1,
            highest_alert_severity = GREATEST(severity, event.data.severity),
            last_alert_at = event.occurred_at
        WHERE patient_id = event.data.patient_id

    def handle_AlertResolved(self, event):
        # Decrement alert count, recompute highest severity
        ...
```

### 2. Alert Queue Projection

```sql
-- =============================================================================
-- Optimized for: "Show me all active alerts across my patient panel"
-- =============================================================================

CREATE TABLE rm_alert_queue (
    alert_id            UUID PRIMARY KEY,
    patient_id          UUID NOT NULL,
    patient_name        VARCHAR(200) NOT NULL,
    patient_mrn         VARCHAR(50) NOT NULL,
    organization_id     UUID NOT NULL,
    programme_type      VARCHAR(10),

    alert_rule_id       UUID,
    severity            VARCHAR(20) NOT NULL,
    title               VARCHAR(500) NOT NULL,
    description         TEXT,

    observation_type    VARCHAR(50),
    trigger_value       NUMERIC(10,4),
    trigger_unit        VARCHAR(20),
    threshold_value     NUMERIC(10,4),

    ai_risk_score       NUMERIC(5,3),
    ai_recommendation   TEXT,

    status              VARCHAR(20) NOT NULL,
    triggered_at        TIMESTAMPTZ NOT NULL,
    acknowledged_at     TIMESTAMPTZ,
    acknowledged_by_name VARCHAR(200),
    escalated_at        TIMESTAMPTZ,
    escalated_to_name   VARCHAR(200),
    resolved_at         TIMESTAMPTZ,

    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_rm_alerts_org_active ON rm_alert_queue(organization_id, severity DESC, triggered_at DESC)
    WHERE status IN ('active', 'escalated');
CREATE INDEX idx_rm_alerts_patient ON rm_alert_queue(patient_id, triggered_at DESC);
```

### 3. Billing Dashboard Projection

```sql
-- =============================================================================
-- Optimized for: "Show billing status for all patients this month"
-- =============================================================================

CREATE TABLE rm_billing_summary (
    billing_period_id   UUID PRIMARY KEY,
    patient_id          UUID NOT NULL,
    patient_name        VARCHAR(200) NOT NULL,
    patient_mrn         VARCHAR(50) NOT NULL,
    organization_id     UUID NOT NULL,
    programme_type      VARCHAR(10) NOT NULL,

    period_start        DATE NOT NULL,
    period_end          DATE NOT NULL,

    -- 99453: Setup
    setup_completed     BOOLEAN NOT NULL DEFAULT false,
    setup_billed        BOOLEAN NOT NULL DEFAULT false,

    -- 99454: Transmission days
    transmission_day_count INT NOT NULL DEFAULT 0,
    is_99454_eligible   BOOLEAN NOT NULL DEFAULT false,
    transmission_dates  DATE[],

    -- 99457: Initial clinical time
    clinical_time_minutes INT NOT NULL DEFAULT 0,
    is_99457_eligible   BOOLEAN NOT NULL DEFAULT false,
    interactive_time_minutes INT NOT NULL DEFAULT 0,

    -- 99458: Additional time increments
    additional_increments INT NOT NULL DEFAULT 0,

    -- Time entries detail
    time_entry_count    INT NOT NULL DEFAULT 0,
    billing_providers   TEXT[],

    -- Claim status
    billing_status      VARCHAR(20) NOT NULL DEFAULT 'tracking',
    cpt_codes_billable  VARCHAR(10)[],
    estimated_revenue   NUMERIC(10,2),
    claim_id            VARCHAR(100),
    paid_amount         NUMERIC(10,2),
    denial_reason       VARCHAR(500),

    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_rm_billing_org ON rm_billing_summary(organization_id, period_start DESC);
CREATE INDEX idx_rm_billing_status ON rm_billing_summary(billing_status, period_end);
CREATE INDEX idx_rm_billing_eligible ON rm_billing_summary(is_99454_eligible, is_99457_eligible)
    WHERE billing_status = 'tracking';
```

### 4. Patient Timeline Projection

```sql
-- =============================================================================
-- Optimized for: "Show me everything that happened for this patient"
-- Chronological timeline of all clinical events
-- =============================================================================

CREATE TABLE rm_patient_timeline (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    patient_id          UUID NOT NULL,
    organization_id     UUID NOT NULL,

    event_category      VARCHAR(30) NOT NULL CHECK (event_category IN (
                            'observation', 'alert', 'task', 'message',
                            'care_plan', 'billing', 'device', 'engagement',
                            'prediction', 'ehr_sync'
                        )),
    event_type          VARCHAR(100) NOT NULL,
    title               VARCHAR(500) NOT NULL,
    description         TEXT,
    severity            VARCHAR(20),
    metadata            JSONB,                          -- Event-specific details

    occurred_at         TIMESTAMPTZ NOT NULL,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_rm_timeline_patient ON rm_patient_timeline(patient_id, occurred_at DESC);
CREATE INDEX idx_rm_timeline_category ON rm_patient_timeline(patient_id, event_category, occurred_at DESC);
```

### 5. Observation Trend Projection

```sql
-- =============================================================================
-- Optimized for: "Show blood pressure trend for this patient over 90 days"
-- Pre-aggregated for chart rendering
-- =============================================================================

CREATE TABLE rm_observation_trends (
    patient_id          UUID NOT NULL,
    observation_type    VARCHAR(50) NOT NULL,
    loinc_code          VARCHAR(20) NOT NULL,

    -- Hourly aggregation bucket
    bucket_hour         TIMESTAMPTZ NOT NULL,
    reading_count       INT NOT NULL DEFAULT 0,

    -- Statistics
    value_min           NUMERIC(10,4),
    value_max           NUMERIC(10,4),
    value_avg           NUMERIC(10,4),
    value_median        NUMERIC(10,4),
    value_stddev        NUMERIC(10,4),

    -- For blood pressure
    systolic_avg        NUMERIC(6,2),
    diastolic_avg       NUMERIC(6,2),

    -- Quality
    avg_quality_score   NUMERIC(3,2),
    artifact_count      INT DEFAULT 0,

    PRIMARY KEY (patient_id, observation_type, bucket_hour)
);

CREATE INDEX idx_rm_trends_type ON rm_observation_trends(observation_type, bucket_hour DESC);

-- Daily aggregation for longer-term trends
CREATE TABLE rm_observation_daily_trends (
    patient_id          UUID NOT NULL,
    observation_type    VARCHAR(50) NOT NULL,
    bucket_date         DATE NOT NULL,
    reading_count       INT NOT NULL DEFAULT 0,
    value_min           NUMERIC(10,4),
    value_max           NUMERIC(10,4),
    value_avg           NUMERIC(10,4),
    systolic_avg        NUMERIC(6,2),
    diastolic_avg       NUMERIC(6,2),

    PRIMARY KEY (patient_id, observation_type, bucket_date)
);
```

### 6. FHIR Export Projection

```sql
-- =============================================================================
-- Optimized for: FHIR R4 resource generation for EHR sync
-- Pre-computed FHIR-shaped data to speed up export
-- =============================================================================

CREATE TABLE rm_fhir_resources (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL,
    patient_id          UUID,
    resource_type       VARCHAR(50) NOT NULL,            -- Patient, Observation, Device, etc.
    local_entity_id     UUID NOT NULL,
    fhir_resource_id    VARCHAR(255),

    -- Pre-rendered FHIR JSON
    fhir_json           JSONB NOT NULL,

    -- Sync state
    last_synced_at      TIMESTAMPTZ,
    needs_sync          BOOLEAN NOT NULL DEFAULT true,
    sync_error          TEXT,
    version             INT NOT NULL DEFAULT 1,

    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_rm_fhir_needs_sync ON rm_fhir_resources(organization_id, resource_type)
    WHERE needs_sync = true;
CREATE INDEX idx_rm_fhir_patient ON rm_fhir_resources(patient_id, resource_type);
```

### 7. Population Analytics Projection

```sql
-- =============================================================================
-- Optimized for: Programme-level analytics and population health dashboards
-- =============================================================================

CREATE TABLE rm_programme_analytics (
    organization_id     UUID NOT NULL,
    programme_type      VARCHAR(10) NOT NULL,
    metric_date         DATE NOT NULL,

    -- Patient counts
    total_enrolled      INT NOT NULL DEFAULT 0,
    active_patients     INT NOT NULL DEFAULT 0,
    new_enrolments      INT NOT NULL DEFAULT 0,
    disenrolments       INT NOT NULL DEFAULT 0,

    -- Adherence
    patients_reading_today INT NOT NULL DEFAULT 0,
    avg_reading_adherence_7d NUMERIC(5,2),
    patients_below_adherence_threshold INT NOT NULL DEFAULT 0,

    -- Alerts
    total_alerts_triggered INT NOT NULL DEFAULT 0,
    critical_alerts     INT NOT NULL DEFAULT 0,
    avg_alert_response_minutes NUMERIC(8,2),
    false_positive_rate NUMERIC(5,4),

    -- Billing
    patients_99454_eligible INT NOT NULL DEFAULT 0,
    patients_99457_eligible INT NOT NULL DEFAULT 0,
    estimated_monthly_revenue NUMERIC(12,2),
    actual_monthly_revenue NUMERIC(12,2),
    denial_rate         NUMERIC(5,4),

    -- Risk distribution
    patients_low_risk   INT NOT NULL DEFAULT 0,
    patients_moderate_risk INT NOT NULL DEFAULT 0,
    patients_high_risk  INT NOT NULL DEFAULT 0,
    patients_critical_risk INT NOT NULL DEFAULT 0,

    PRIMARY KEY (organization_id, programme_type, metric_date)
);
```

---

## Command Processing

Commands are validated against business rules before emitting events:

```python
class RecordObservationCommand:
    """
    Validates and processes incoming device readings.
    Business rules:
    - Patient must be enrolled and active
    - Device must be assigned and active
    - Value must be within physiologically plausible range
    - Duplicate detection via idempotency key
    """

    def execute(self, command):
        # 1. Load aggregate from event stream
        session = PatientMonitoringSession.load(command.patient_id)

        # 2. Validate business rules
        if not session.is_active:
            raise PatientNotActiveError()

        if command.value_numeric is not None:
            plausible_range = PLAUSIBLE_RANGES[command.observation_type]
            if not plausible_range.contains(command.value_numeric):
                raise ImplausibleValueError(command.value_numeric, plausible_range)

        # 3. Apply domain logic
        observation_event = session.record_observation(
            observation_type=command.observation_type,
            loinc_code=command.loinc_code,
            values=command.values,
            effective_at=command.effective_at,
            data_quality_score=command.data_quality_score,
            data_source=command.data_source,
        )

        # 4. Check alert rules
        alert_events = session.evaluate_alert_rules(observation_event)

        # 5. Persist events atomically
        event_store.append(
            stream_id=session.id,
            expected_version=session.version,
            events=[observation_event] + alert_events
        )

        # 6. Publish to message broker for projections
        message_broker.publish([observation_event] + alert_events)
```

### Aggregate Loading with Snapshots

```python
class PatientMonitoringSession:
    """
    Aggregate root for the clinical monitoring bounded context.
    Manages the patient's current monitoring state, alert rules,
    and baseline values.
    """

    @classmethod
    def load(cls, patient_id):
        # Try snapshot first
        snapshot = snapshot_store.get_latest(patient_id)
        if snapshot:
            session = cls.from_snapshot(snapshot)
            # Replay only events after snapshot
            events = event_store.load(
                stream_id=patient_id,
                after_version=snapshot.version
            )
        else:
            session = cls(patient_id)
            events = event_store.load(stream_id=patient_id)

        for event in events:
            session.apply(event)

        # Create snapshot every 1000 events to bound replay time
        if session.version - (snapshot.version if snapshot else 0) > 1000:
            snapshot_store.save(session.to_snapshot())

        return session
```

---

## Event Flow Diagram

```
Device Reading
      |
      v
  [API Gateway]
      |
      v
  [Command Handler]
      |
      ├── Validate & apply domain logic
      ├── Emit ObservationRecorded event
      ├── Evaluate alert rules
      └── Emit AlertTriggered event (if threshold breached)
            |
            v
      [Event Store]  ───append───>  events table
            |
            v
      [Message Broker (Kafka/NATS)]
            |
            ├──> [Dashboard Projection Builder]   -> rm_patient_summary
            ├──> [Alert Queue Projection Builder]  -> rm_alert_queue
            ├──> [Billing Projection Builder]      -> rm_billing_summary
            ├──> [Timeline Projection Builder]     -> rm_patient_timeline
            ├──> [Trend Projection Builder]        -> rm_observation_trends
            ├──> [FHIR Export Projection Builder]  -> rm_fhir_resources
            ├──> [Analytics Projection Builder]    -> rm_programme_analytics
            ├──> [AI Pipeline]                     -> baseline computation
            └──> [Notification Service]            -> push notifications
```

---

## Pros

1. **Immutable audit trail by construction**: In a HIPAA-regulated environment, the ability to answer "what happened, when, and who did it" is non-negotiable. Event sourcing provides this for free — every state change is a recorded fact. There is no separate audit log to maintain or risk getting out of sync with the actual data. This is the single most compelling advantage for healthcare.

2. **Perspective conflict resolution**: The RPM domain serves fundamentally different stakeholders — clinicians need clinical views, billing staff need reimbursement views, compliance needs audit views, AI needs feature vectors. CQRS lets each consumer have its own optimized read model without compromise. The billing projection tracks transmission days and clinical minutes precisely; the dashboard projection denormalizes patient summaries for sub-second rendering; the AI pipeline gets raw event streams for feature engineering.

3. **Temporal queries and point-in-time reconstruction**: "What was this patient's blood pressure trend when the nurse acknowledged the alert on March 15th?" Event sourcing can reconstruct the exact state at any point in time by replaying events up to that moment. This is invaluable for clinical incident review, billing audits, and quality improvement.

4. **Write scalability**: The event store is append-only, which is the most scalable write pattern. High-frequency CGM data (every 5 minutes per patient) can be ingested as ObservationRecorded events without contending with update locks. Projections process events asynchronously, decoupling write throughput from read model complexity.

5. **Corrective events instead of destructive updates**: When a value needs correction, the system emits an ObservationAmended event rather than overwriting the original. Both the original and corrected values are preserved, which aligns with clinical documentation standards where amendments must preserve the original record.

6. **Independent deployment of read models**: New projections can be added without changing the write side. Need a new population health dashboard? Build a new projection, replay events from the beginning, and deploy. No schema migration required on the write side.

7. **Natural fit for event-driven integrations**: FHIR sync, EHR integration, and CDS Hooks are inherently event-driven. The event stream naturally feeds these integrations without polling or batch export.

---

## Cons

1. **Significant complexity increase**: Event sourcing requires teams to understand aggregates, event streams, projections, eventual consistency, idempotency, and compensating events. Most healthcare IT teams are accustomed to CRUD patterns. The learning curve is steep and the risk of implementation errors is real.

2. **Eventual consistency in read models**: Care team dashboards will show data that is milliseconds to seconds behind the event store. In most RPM scenarios this is acceptable (readings arrive asynchronously anyway), but it can confuse users who expect immediate consistency. Alert notifications must be handled carefully — a critical alert cannot wait for a projection rebuild.

3. **Projection rebuild time**: If a projection has a bug, it must be rebuilt by replaying all events from the beginning. For a platform with 50,000 patients and years of observations, this can take hours or days. Strategies to mitigate: snapshots, parallel replay, and partitioned projections. But it remains an operational burden.

4. **Event schema evolution is painful**: Once an event type is published, its schema becomes a contract. Adding fields is easy (new fields default to null), but renaming fields, removing fields, or changing semantics requires versioning events. Over years, the event catalogue can accumulate multiple versions of the same logical event, adding complexity to projection code.

5. **Storage overhead**: Events are never deleted (by design), and read models duplicate data. A single ObservationRecorded event appears in the event store, the dashboard projection, the trend projection, the timeline projection, the FHIR projection, and the analytics projection. Total storage is 4-6x what a normalized relational model would require.

6. **Operational complexity**: Running Kafka (or NATS), multiple projection workers, the event store, and multiple read model databases requires sophisticated infrastructure and monitoring. Projection lag monitoring, dead letter queues for failed events, and replay orchestration all need tooling. This is a significant step up from "one PostgreSQL database."

7. **Testing difficulty**: Testing event-sourced systems requires testing both the command handlers (event emission) and the projections (event consumption). Integration testing the full pipeline is more complex than testing CRUD operations.

---

## Migration and Scaling Considerations

### Starting with CQRS without Full Event Sourcing

Teams can adopt CQRS incrementally:
1. **Phase 1**: Separate read and write models in the same PostgreSQL database. Write to normalized tables, maintain materialized views for dashboards.
2. **Phase 2**: Introduce an event log table alongside the write model. Emit events for new writes while keeping the write model as the source of truth.
3. **Phase 3**: Make the event store the source of truth. Derive the write model from events. This is full event sourcing.

### Event Store Scaling

| Scale | Architecture |
|-------|-------------|
| < 10M events/month | Single PostgreSQL instance with partitioned events table |
| 10M - 100M events/month | PostgreSQL with Citus extension for horizontal partitioning |
| 100M - 1B events/month | EventStoreDB cluster or Apache Kafka with compacted topics |
| > 1B events/month | Kafka + dedicated event store (e.g., Axon Server, Kurrent) |

### Projection Infrastructure

- Each projection runs as an independent service/worker
- Use Kafka consumer groups for parallel processing within a projection
- Monitor projection lag (time between event occurrence and read model update)
- Alert if projection lag exceeds 30 seconds for clinical projections, 5 minutes for billing/analytics

### Event Retention and Archival

- Hot storage: Last 2 years of events in the primary event store
- Warm storage: 2-7 years in compressed, read-only partitions
- Cold storage: 7+ years archived to object storage (S3/GCS) for regulatory compliance
- Event replay from cold storage is possible but slow — snapshots reduce the need

### Disaster Recovery

- Event store replication is critical — loss of events means loss of the source of truth
- Cross-region event store replication with RPO < 1 minute
- Projection databases can be rebuilt from events, so they do not need independent backup (but rebuilding takes time, so backups are still recommended for faster recovery)

### Technology Recommendations

| Concern | Recommendation |
|---------|---------------|
| Event Store | PostgreSQL 16+ (start here) or EventStoreDB (if team has experience) |
| Message Broker | NATS JetStream (simpler) or Apache Kafka (if already in use) |
| Read Model Database | PostgreSQL for all projections initially |
| Projection Framework | Custom workers with checkpoint tracking, or Marten (.NET) / Axon (Java) |
| Monitoring | Prometheus + Grafana with custom metrics for projection lag |
| Event Schema Registry | JSON Schema or Avro with a schema registry |
| Idempotency | Idempotency key table with TTL-based cleanup |

This model is best suited for teams with event-sourcing experience building a platform where audit trail completeness, temporal queries, and stakeholder-specific views are top priorities. The operational complexity is justified when the alternative — bolting audit logging, temporal queries, and multiple view-specific caches onto a CRUD system — would create equal or greater complexity with worse guarantees.
