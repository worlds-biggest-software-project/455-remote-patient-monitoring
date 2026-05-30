# Remote Patient Monitoring — Phased Development Plan

> Project: `455-remote-patient-monitoring` · Created: 2026-05-30
> Purpose: Provide sufficient detail for Claude Code (Opus) to implement each phase end-to-end.

This plan synthesizes `research.md`, `features.md`, `standards.md`, `README.md`, and `data-model-suggestion-4.md` (TimescaleDB + PostgreSQL hybrid — selected as the canonical data model). The platform is an open-source, self-hostable RPM system that ingests connected-device data, drives configurable + AI-assisted clinical alerting, manages care-team workflows, automates CMS RPM billing, and integrates with EHRs over FHIR R4 / SMART on FHIR / CDS Hooks.

---

## Core Requirements (Synthesis)

- **What it does**: Securely ingests biometric readings from connected medical devices and wearables, normalises them to a single standard (FHIR R4 + LOINC), stores them as time-series, evaluates configurable and per-patient AI-tuned alert rules, surfaces alerts and trends to care teams, tracks clinical time for CMS RPM/CCM billing, and exchanges data with EHRs via open standards.
- **Primary personas**: (1) **Monitoring nurse / care coordinator** — works an alert queue, acknowledges/escalates, logs time; (2) **Billing administrator** — verifies CPT eligibility, exports claims; (3) **Physician** — reviews trends, signs notes, consumes CDS Hooks cards inside the EHR; (4) **Patient** — pairs devices, takes readings, sees their own data via mobile app; (5) **System admin** — configures organisations, programmes, alert rules, integrations.
- **Key differentiators**: open-source + self-hostable (no incumbent offers this); AI-native dynamic per-patient thresholds available to all deployments (vs. Biofourmis enterprise-only); generative-AI progress notes (vs. Validic); standards-first EHR integration (FHIR R4, SMART on FHIR, CDS Hooks).
- **MVP scope** (features.md "Must-have"): top-5 device-type ingestion, configurable threshold alerts, care-team dashboard (patient list / trends / alert queue), CPT time-tracking + billing reports (99453/99454/99457/99458), FHIR R4 Patient + Observation export, HIPAA-grade encryption + audit.
- **v1.1 scope**: SMART on FHIR launch, AI dynamic thresholds, generative-AI narrative summaries, CGM integration (Dexcom, FreeStyle Libre), CDS Hooks, RPM+CCM multi-programme, population analytics.
- **Backlog**: Hospital@Home, public REST API + webhooks, conversational AI check-ins, international billing, advanced data-quality scoring, e-signature enrolment, RTM/PCM.
- **Deployment model**: Hybrid — primary target is self-hosted via Docker Compose / Helm; same image runs as managed cloud. API-first with a server-rendered clinician web app and native mobile apps.
- **Integration surface**: device vendor APIs (Withings, Dexcom, iHealth, Omron), Apple HealthKit / Google Health Connect (via mobile SDKs), EHR FHIR endpoints (Epic, Cerner) for export + SMART launch + CDS Hooks, LLM provider (for AI features), email/SMS notification providers.
- **Standards the software must implement**: FHIR R4 (4.0.1) + FHIR PHD IG mapping with LOINC codes; SMART App Launch v2 (OAuth 2.0 + PKCE, RFC 6749/7519); CDS Hooks v2.0; OpenAPI 3.1 for the public API; HIPAA Security Rule technical safeguards mapped to NIST SP 800-53 (AC/AU/SC/IA); SARIF is not relevant. IEC 62304 / ISO 14971 lifecycle + risk discipline for the alert engine (Safety Class B).

---

## Technology Decisions

| Concern | Choice | Rationale |
|---------|--------|-----------|
| Primary language | **Python 3.12** | Strongest ecosystem for the AI/ML alert tuning and forecasting that is the project's core differentiator (scikit-learn, statsmodels, numpy), plus mature FHIR (`fhir.resources`) and async web tooling. One language across ingestion, alerting, billing, and ML reduces context-switching. |
| API framework | **FastAPI** | Native async (needed for high-volume ingestion + webhooks), Pydantic v2 models give typed request/response, and it auto-generates the **OpenAPI 3.1** spec required by standards.md. |
| ASGI server | **Uvicorn** behind **Gunicorn** | Production-grade async serving with worker management. |
| Database | **PostgreSQL 16 + TimescaleDB 2.x** | Selected data model (suggestion 4). RPM is a time-series problem inside a clinical workflow app: hypertables auto-partition observations, continuous aggregates power trend charts + billing day-counts, native compression gives 90%+ storage reduction. Relational tables (patients, billing, care teams) coexist in the same instance so FKs/JOINs/pgcrypto work across both layers. |
| PHI encryption at rest | **pgcrypto (column-level AES-256) + volume encryption** | Defence in depth for HIPAA Security Rule §164.312; PHI columns encrypted, volume-level for everything else. |
| Audit logging | **pgAudit + an application `audit_events` hypertable** | HIPAA audit controls; pgAudit captures DB-level access, app-level table records who-viewed-what for clinical access. |
| ORM / migrations | **SQLAlchemy 2.0 + Alembic** | Async ORM support; Alembic generates versioned migrations including raw SQL for hypertable/continuous-aggregate creation. |
| Task queue | **Celery + Redis** | Async workloads: device-API polling, alert evaluation, AI inference, billing rollups, FHIR pushes, notifications. Celery Beat for scheduled jobs (nightly billing, baseline recompute). |
| Cache / broker | **Redis 7** | Celery broker + dashboard materialised-view cache + rate-limit counters. |
| Frontend (clinician) | **Next.js 15 (React, TypeScript) + shadcn/ui + Recharts** | Server-rendered dashboard for fast patient-list loads; Recharts for trend charts; component library for rapid, accessible clinical UI. Also the SMART on FHIR launch target. |
| Mobile (patient) | **React Native (Expo)** | Single codebase for iOS + Android; bridges to **HealthKit** and **Health Connect**; handles BLE device pairing. |
| LLM integration | **Provider-abstracted client (OpenAI-compatible) via a thin `llm` module** | Generative progress notes + narrative summaries; abstraction allows self-hosted models (Llama) for on-prem HIPAA deployments. |
| ML / forecasting | **scikit-learn + statsmodels + numpy/pandas** | Per-patient baseline estimation, anomaly detection, deterioration forecasting. No deep-learning dependency for MVP/v1.1; keeps the alert engine explainable (IEC 62304 Class B). |
| FHIR | **`fhir.resources` (Pydantic FHIR R4 models)** | Typed FHIR resource construction/validation for export, SMART, CDS Hooks. |
| Auth | **OAuth 2.0 + JWT (Authlib)**; SMART App Launch v2 for EHR; internal RBAC | RFC 6749/7519; PKCE for SPA/mobile; short-lived access tokens per HIPAA access control. |
| Notifications | **Pluggable providers**: SMTP (email), Twilio adapter (SMS), web push | Care-team escalation + patient reminders; provider interface keeps deployments BAA-flexible. |
| Containerisation | **Docker + docker-compose; Helm chart for k8s** | Self-host story is a core differentiator; one image, multiple deployment modes. |
| Testing | **pytest + pytest-asyncio + httpx + testcontainers** | Unit + integration; testcontainers spins a real TimescaleDB for hypertable tests; `respx` mocks vendor/EHR HTTP. Frontend: **Vitest + Playwright**. |
| Code quality | **ruff (lint+format) + mypy (strict) + pyright** | Fast lint/format/type-check; strict typing supports IEC 62304 traceability. |
| Package manager | **uv** (Python), **pnpm** (JS) | Fast, reproducible dependency resolution. |
| CI | **GitHub Actions** | Lint, type-check, test (with TimescaleDB service), Docker build, SBOM generation (per FDA cybersecurity guidance). |
| Observability | **structlog (JSON logs) + Prometheus metrics + OpenTelemetry traces** | Operability for self-hosters; SOC 2 availability evidence. |

### Project Structure

```
remote-patient-monitoring/
├── pyproject.toml                  # uv-managed; deps, ruff, mypy, pytest config
├── docker-compose.yml              # postgres+timescale, redis, api, worker, web
├── docker-compose.dev.yml          # dev overrides (hot reload, seed data)
├── Dockerfile                      # multi-stage build for api+worker
├── alembic.ini
├── deploy/
│   └── helm/                       # k8s chart
├── docs/
│   ├── architecture.md
│   ├── risk-management.md          # ISO 14971 hazard analysis for alert engine
│   └── openapi.json                # generated
├── migrations/                     # alembic versions (incl. raw-SQL hypertables)
├── src/rpm/
│   ├── main.py                     # FastAPI app factory
│   ├── config.py                   # Pydantic Settings (env-driven)
│   ├── db/
│   │   ├── session.py              # async engine/session
│   │   ├── models/                 # SQLAlchemy models (relational + hypertable)
│   │   └── crypto.py               # pgcrypto helpers for PHI columns
│   ├── domain/                     # pure business logic, no I/O
│   │   ├── observations.py
│   │   ├── alerting/
│   │   │   ├── engine.py           # rule evaluation
│   │   │   ├── rules.py            # rule types + dataclasses
│   │   │   └── dynamic.py          # AI baseline/threshold logic
│   │   ├── billing/
│   │   │   ├── time_tracking.py
│   │   │   └── cpt.py              # CPT eligibility state machines
│   │   └── quality.py              # data-quality / artifact scoring
│   ├── ingestion/
│   │   ├── normaliser.py           # device payload -> canonical observation
│   │   ├── adapters/               # withings, dexcom, ihealth, healthkit...
│   │   └── phd.py                  # ISO/IEEE 11073 -> FHIR PHD mapping
│   ├── fhir/
│   │   ├── export.py               # canonical -> FHIR R4 resources
│   │   ├── smart.py                # SMART App Launch
│   │   └── cds_hooks.py            # CDS Hooks service
│   ├── ai/
│   │   ├── llm.py                  # provider-abstracted client
│   │   ├── summaries.py            # generative progress notes
│   │   └── forecasting.py          # deterioration models
│   ├── api/
│   │   ├── deps.py                 # auth, db, RBAC dependencies
│   │   ├── routers/                # patients, devices, observations, alerts,
│   │   │                           #   billing, care_team, fhir, cds, ingest, auth
│   │   └── schemas/                # Pydantic request/response models
│   ├── workers/
│   │   ├── celery_app.py
│   │   └── tasks/                  # poll_devices, evaluate_alerts, billing_rollup,
│   │                               #   recompute_baselines, push_fhir, notify
│   ├── auth/                       # OAuth2, JWT, RBAC, password
│   ├── notifications/              # email/sms/push provider interface
│   └── audit.py                    # audit_events writer
├── web/                            # Next.js clinician app
├── mobile/                         # React Native (Expo) patient app
└── tests/
    ├── unit/
    ├── integration/                # testcontainers TimescaleDB, respx mocks
    ├── e2e/
    └── fixtures/                   # sample device payloads, FHIR resources
```

The structure groups by concern (domain logic, ingestion, FHIR, AI, API, workers) so each phase adds modules without restructuring. `domain/` stays I/O-free for testability and IEC 62304 unit-test traceability.

---

## Phase 1: Foundation & Data Layer

### Purpose
Establish the project skeleton, configuration, database (PostgreSQL + TimescaleDB), the relational + hypertable schema, migrations, encryption, and audit logging. After this phase the system can be stood up with `docker compose up`, migrations apply cleanly, and the core entities exist — but no clinical behaviour yet. Everything downstream depends on this.

### Tasks

#### 1.1 — Project scaffolding & configuration

**What**: Create the repo skeleton, dependency management, container setup, and a typed settings module.

**Design**:
- `pyproject.toml` with deps (fastapi, uvicorn, gunicorn, sqlalchemy[asyncio], asyncpg, alembic, celery[redis], pydantic, pydantic-settings, fhir.resources, authlib, structlog) and tool config (ruff, mypy strict, pytest).
- `src/rpm/config.py` — Pydantic `Settings`:

```python
class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_prefix="RPM_", env_file=".env")
    database_url: PostgresDsn
    redis_url: RedisDsn
    pgcrypto_key: SecretStr               # symmetric key id / passphrase for PHI columns
    jwt_secret: SecretStr
    jwt_access_ttl_seconds: int = 900
    llm_provider: Literal["openai", "azure", "local", "disabled"] = "disabled"
    llm_base_url: str | None = None
    llm_api_key: SecretStr | None = None
    environment: Literal["dev", "staging", "prod"] = "dev"
    log_level: str = "INFO"
```
- `docker-compose.yml`: services `db` (image `timescale/timescaledb:latest-pg16`), `redis`, `api`, `worker`, `beat`, `web`. Healthchecks on db/redis; api depends_on healthy db.
- `Dockerfile`: multi-stage (uv install → slim runtime), single image used for api/worker via command override.
- `src/rpm/main.py`: `create_app()` factory wiring routers, structlog, exception handlers, `/healthz` and `/readyz`.

**Testing**:
- `Unit: Settings loads from env vars with prefix RPM_ → correct typed values; missing database_url → ValidationError`.
- `Unit: create_app() returns FastAPI instance with /healthz registered`.
- `Integration: GET /healthz → 200 {"status":"ok"}; GET /readyz with db down → 503`.
- `Integration: docker compose config validates (CI lints the compose file)`.

#### 1.2 — Database schema: relational core

**What**: SQLAlchemy models + Alembic migration for organisations, patients, providers, care_teams, device_types, patient_devices, monitoring_programmes, programme_enrolments.

**Design**: Implement the relational tables from `data-model-suggestion-4.md` exactly. PHI columns (patient first/last name, DOB, MRN, address, phone) stored via pgcrypto. Example model:

```python
class Patient(Base):
    __tablename__ = "patients"
    id: Mapped[UUID] = mapped_column(primary_key=True, default=uuid4)
    organization_id: Mapped[UUID] = mapped_column(ForeignKey("organizations.id"))
    mrn_enc: Mapped[bytes]                 # pgp_sym_encrypt(mrn, key)
    first_name_enc: Mapped[bytes]
    last_name_enc: Mapped[bytes]
    date_of_birth_enc: Mapped[bytes]
    enrollment_date: Mapped[date]
    status: Mapped[str] = mapped_column(default="active")  # active|paused|disenrolled
    risk_score: Mapped[Decimal | None]
    risk_tier: Mapped[str | None]          # low|medium|high
    created_at: Mapped[datetime]; updated_at: Mapped[datetime]
    __table_args__ = (UniqueConstraint("organization_id", "mrn_hash"),)
```
- `db/crypto.py`: helpers `encrypt_phi(value, key)` / `decrypt_phi(col, key)` emitting `pgp_sym_encrypt`/`pgp_sym_decrypt`; plus a deterministic `mrn_hash` (HMAC) column for uniqueness/lookup without decrypting.
- Enumerate lifecycle states as `Literal` types and DB `CHECK` constraints: patient.status, enrolment.status, device.status.
- Alembic migration 0001 creates `CREATE EXTENSION pgcrypto`, all relational tables, indexes (`idx_patients_org_status`, `idx_patients_risk`, `idx_patient_devices_patient`).

**Testing**:
- `Unit: encrypt_phi → decrypt_phi round-trips a string`.
- `Integration (testcontainers): apply migration 0001 → all tables + indexes exist (query pg_indexes)`.
- `Integration: insert patient with encrypted MRN; SELECT pgp_sym_decrypt → original MRN`.
- `Integration: duplicate (organization_id, mrn_hash) → IntegrityError`.
- `Integration: patient.status = 'bogus' → CHECK constraint violation`.

#### 1.3 — TimescaleDB hypertables & continuous aggregates

**What**: Migration creating the `observations`, `device_telemetry`, `alerts` hypertables, their compression/retention policies, and continuous aggregates (`observations_hourly/daily/weekly`, `alert_analytics_daily`).

**Design**: Use raw SQL in Alembic (op.execute) for hypertable + continuous-aggregate DDL — copy verbatim from `data-model-suggestion-4.md`:
- `observations` hypertable (1-day chunks), composite key `(time, id)`, BP/glucose typed columns + `extended_values JSONB` for spirometry/sleep/activity/ECG; indexes `idx_obs_patient_time`, `idx_obs_patient_type_time`, `idx_obs_loinc`, partial `idx_obs_quality`; compression segmented by `(patient_id, observation_type)` after 7 days; 3-year retention.
- `observations_hourly/daily/weekly` continuous aggregates with their refresh policies; daily includes glucose time-in-range bucket counts and first/last reading times (used by billing adherence).
- `device_telemetry` hypertable (7-day chunks) and `alerts` hypertable (7-day chunks) + `alert_analytics_daily`.
- FK integrity to `patients`/`patient_devices` is enforced at the application layer (hypertables don't support inbound FKs cleanly); document this in `docs/architecture.md`.

**Testing**:
- `Integration (testcontainers): after migration, SELECT * FROM timescaledb_information.hypertables → observations, device_telemetry, alerts present`.
- `Integration: insert 48h of synthetic BP readings; refresh observations_hourly; query → correct hourly avg/min/max counts`.
- `Integration: observations_daily glucose time-in-range counts match hand-computed values for a fixed fixture`.
- `Integration: compression policy registered (query timescaledb_information.jobs)`.

#### 1.4 — Audit logging & access trail

**What**: Application-level audit trail + pgAudit configuration.

**Design**:
- `audit_events` hypertable: `(time, actor_id, actor_role, action, resource_type, resource_id, patient_id, ip, user_agent, outcome, detail JSONB)`. Actions: `view|create|update|delete|export|login|login_failed`.
- `src/rpm/audit.py`: `record(event: AuditEvent)` async writer + a FastAPI dependency `audit_phi_access` that logs every read of patient clinical data (HIPAA §164.312(b)).
- Enable pgAudit in the timescaledb image config (log writes/DDL).

**Testing**:
- `Unit: AuditEvent serialises actor/resource/action correctly`.
- `Integration: calling audit.record then querying audit_events returns the row with patient_id`.
- `Integration: a route wrapped with audit_phi_access produces exactly one audit_events row on success`.

---

## Phase 2: Identity, Auth & RBAC

### Purpose
Add authentication and role-based access control so every subsequent endpoint can be protected and every action attributed (required before any PHI flows). Provides login, token issuance, provider/user management, and the dependency-injection auth layer used by all routers.

### Tasks

#### 2.1 — User accounts & password auth

**What**: Provider/user authentication with secure password storage and JWT issuance.

**Design**:
- Extend `providers` with `password_hash` (argon2id via `argon2-cffi`) for non-SSO deployments.
- `POST /auth/token` (OAuth2 password grant) → `{access_token, refresh_token, token_type, expires_in}`. Access token JWT (RFC 7519) claims: `sub` (provider id), `org` (organization_id), `role`, `scopes`, `exp` (15 min). Refresh token opaque, stored hashed in `refresh_tokens` table, 30-day TTL, rotating.
- `auth/deps.py`: `get_current_user()` decodes/validates JWT; `require_role(*roles)` and `require_scope(*scopes)` dependencies.

**Testing**:
- `Unit: argon2 hash+verify round-trip; wrong password → False`.
- `Integration: POST /auth/token valid creds → 200 with JWT; invalid → 401 + login_failed audit event`.
- `Integration: expired token → 401; tampered signature → 401`.
- `Integration: refresh rotates token; reusing old refresh token → 401`.

#### 2.2 — RBAC model

**What**: Role and scope model spanning the org boundary (multi-tenant isolation).

**Design**:
- Roles: `admin`, `physician`, `nurse`, `care_coordinator`, `billing`, `read_only`. Scope map (e.g. nurse → `patients.read`, `alerts.read`, `alerts.write`, `time.write`; billing → `billing.read`, `billing.export`).
- **Org isolation**: every patient-scoped query filters by `current_user.org`. A reusable `scoped_patient(patient_id)` dependency 404s if the patient is in another org (prevents cross-tenant PHI leakage).
- Capability matrix documented in `docs/architecture.md`.

**Testing**:
- `Unit: scope map returns correct scopes per role`.
- `Integration: nurse hitting a billing.export route → 403`.
- `Integration: user in org A requesting org B patient → 404 (not 403, to avoid existence disclosure) + audit event`.

---

## Phase 3: Device Ingestion & Normalisation

### Purpose
The data intake heart of the platform. Accept device readings from multiple sources, normalise them into the canonical observation model with LOINC codes (FHIR PHD IG), attach data-quality scores, and persist to the observations hypertable. After this phase, real biometric data flows in and is queryable as trends. This is the foundation the alert engine and billing both consume.

### Tasks

#### 3.1 — Canonical observation model & normaliser

**What**: A device-agnostic internal representation and the mapping logic from raw payloads to it.

**Design**:
```python
@dataclass(frozen=True)
class CanonicalObservation:
    patient_id: UUID
    patient_device_id: UUID | None
    observation_type: ObsType            # bp, spo2, weight, glucose, hr, steps, temp...
    loinc_code: str                      # e.g. 85354-9 (BP panel), 2339-0 (glucose)
    taken_at: datetime
    value_numeric: Decimal | None
    value_unit: str | None
    systolic: Decimal | None
    diastolic: Decimal | None
    glucose_mg_dl: Decimal | None
    cgm_trend_arrow: str | None
    extended_values: dict | None         # spirometry/sleep/activity/ECG
    data_source: Literal["device","manual","mobile_app","vendor_api","fhir"]
```
- `ingestion/normaliser.py`: `normalise(raw: dict, device_type: DeviceType) -> list[CanonicalObservation]`. A registry maps `(observation_type)` → LOINC + canonical unit + UCUM conversion. BP splits into systolic/diastolic + computes MAP. Unit conversions (lb→kg, mg/dL↔mmol/L) applied consistently.
- LOINC table seeded for top-5 types: systolic 8480-6, diastolic 8462-4, BP panel 85354-9, SpO2 59408-5, body weight 29463-7, glucose 2339-0, heart rate 8867-4, steps 55423-8.

**Testing**:
- `Unit: normalise(Omron BP payload) → CanonicalObservation with systolic/diastolic/MAP and LOINC 85354-9`.
- `Unit: weight in lb → kg conversion correct to 2dp`.
- `Unit: unknown observation_type → NormalisationError naming the field`.
- `Fixture: each sample payload in tests/fixtures/devices/ normalises without error`.

#### 3.2 — Data-quality / artifact scoring

**What**: A confidence score and motion-artifact flag per reading to combat alarm fatigue at the source.

**Design**:
- `domain/quality.py`: `score(obs, recent: list[CanonicalObservation]) -> QualityResult(score: float, is_artifact: bool, reasons: list[str])`. Heuristics for MVP: physiologic range checks per type (e.g. SpO2 50–100, HR 20–250), rate-of-change limits vs. last reading, duplicate-timestamp detection. Score in [0,1]; `< 0.7` flags low quality (matches `idx_obs_quality`).

**Testing**:
- `Unit: SpO2 = 30 → is_artifact True, reason "out_of_physiologic_range"`.
- `Unit: HR jump 60→210 in 30s → low score, reason "implausible_rate_of_change"`.
- `Unit: normal reading → score >= 0.9, is_artifact False`.

#### 3.3 — Ingestion endpoint & persistence

**What**: An authenticated ingestion API and the persistence path into the observations hypertable + device telemetry.

**Design**:
- `POST /ingest/observations` (scope `ingest.write`, used by mobile app + gateway). Body: `{patient_device_id, readings: [{type, taken_at, values{...}, source}]}`. Pipeline: resolve device→patient (org check) → normalise → quality-score → bulk-insert to `observations` → write `device_telemetry` sync event → enqueue `evaluate_alerts` task for affected patient. Returns `{accepted: n, rejected: [{index, reason}]}` (207-style partial success → HTTP 200 with body detail).
- Idempotency: `(patient_device_id, taken_at, loinc_code)` dedupe within the request and a recent-window check.
- Bulk insert via `INSERT ... ON CONFLICT DO NOTHING`.

**Testing**:
- `Integration (testcontainers): POST 3 BP readings → 200, accepted=3, rows in observations, telemetry sync event written`.
- `Integration: device belonging to another org → 404, nothing inserted`.
- `Integration: duplicate reading in same request → accepted once, one row`.
- `Integration: one out-of-range reading among valid ones → accepted with is_motion_artifact=true, all stored`.
- `Integration: ingestion enqueues exactly one evaluate_alerts task per patient (mock Celery)`.

#### 3.4 — Vendor API adapters (Withings, Dexcom) + polling

**What**: Adapter pattern + scheduled Celery tasks to pull data from vendor cloud APIs.

**Design**:
- `ingestion/adapters/base.py`:
```python
class DeviceAdapter(Protocol):
    async def fetch(self, link: DeviceLink, since: datetime) -> list[dict]: ...
    def map(self, raw: dict) -> list[CanonicalObservation]: ...
```
- `withings.py` and `dexcom.py` implement OAuth2 token refresh (RFC 6749) + REST fetch (per standards.md vendor docs). `device_links` table stores per-patient OAuth tokens (encrypted), last_sync cursor.
- Celery Beat task `poll_devices` runs every 15 min: for each active link, fetch since cursor, run normalise+quality+persist (reuse 3.3 pipeline), advance cursor, write telemetry.
- HTTP via httpx with retry/backoff; vendor errors recorded as telemetry `error` events.

**Testing**:
- `Integration (respx-mocked Withings): fetch returns 2 BP measures → mapped + persisted, cursor advanced`.
- `Integration (respx): 401 from vendor → token refresh attempted; persistent 401 → link marked needs_reauth, telemetry error event`.
- `Unit: dexcom CGM payload → glucose_mg_dl + cgm_trend_arrow mapped, LOINC 2339-0`.

---

## Phase 4: Alert Engine (Configurable Thresholds)

### Purpose
Turn raw readings into clinical signal. Implement the rule model and a deterministic evaluation engine producing alerts with severity, cooldown, and escalation — the table-stakes capability of every RPM platform and the MVP's clinical core. Treated as IEC 62304 Safety Class B: pure, fully unit-tested `domain/alerting` logic with a documented hazard analysis.

### Tasks

#### 4.1 — Alert rule model

**What**: Persist configurable rules at org / programme / patient scope.

**Design**: Implement `alert_rules` from the data model. Rule types via `threshold_type`:
```python
class ThresholdType(StrEnum):
    STATIC_HIGH_LOW = "static_high_low"     # value > high or < low
    DEVIATION = "deviation"                  # |value - baseline| > k*stddev (Phase 8 fills baseline)
    TREND = "trend"                          # sustained rise/fall over trend_window_hours
    MISSING_DATA = "missing_data"            # no reading in missing_data_hours
```
- Severity: `info|warning|critical`. `cooldown_minutes`, `requires_acknowledgement`, `auto_escalation_minutes`, `escalation_provider_id`.
- Precedence: patient-scoped rule overrides programme-scoped overrides org-scoped for the same observation_type.
- CRUD endpoints under `/alert-rules` (admin/physician scope).

**Testing**:
- `Integration: create org rule + patient override for BP → resolver returns patient rule`.
- `Unit: rule with neither high nor low for STATIC_HIGH_LOW → validation error`.

#### 4.2 — Evaluation engine

**What**: Pure function that, given a new observation + applicable rules + recent history, returns alerts to raise.

**Design**:
```python
def evaluate(obs: CanonicalObservation,
             rules: list[AlertRule],
             recent: list[CanonicalObservation],
             last_alert_at: dict[UUID, datetime]) -> list[AlertDecision]: ...
```
- `AlertDecision`: rule_id, severity, title, description, trigger_value, threshold_value.
- STATIC: compare value (BP uses systolic/diastolic separately). TREND: linear slope over window beyond threshold. MISSING_DATA evaluated by a scheduled sweep, not on ingest. Cooldown: suppress if `now - last_alert_at[rule] < cooldown_minutes`.
- Engine is I/O-free and deterministic. Hazard analysis in `docs/risk-management.md` enumerates false-negative risks (missed critical reading) and the mitigations (range pre-checks, redundant MISSING_DATA sweep).

**Testing** (extensive — Class B):
- `Unit: systolic 185 with high=180 → critical AlertDecision; 175 → none`.
- `Unit: within cooldown window → suppressed; after cooldown → raised`.
- `Unit: TREND of +3 mmHg/reading over 6h crossing slope threshold → alert`.
- `Unit: artifact-flagged reading → no alert (quality gate)`.
- `Unit: patient override stricter than org rule → override applied`.
- Property test: random valid readings never raise an alert when no rule applies.

#### 4.3 — Alert persistence, ack/resolve, escalation

**What**: Wire the engine into the worker; persist alerts; provide ack/resolve workflow + auto-escalation.

**Design**:
- Celery task `evaluate_alerts(patient_id)`: load applicable rules + recent window + last_alert map → `evaluate()` → insert `AlertDecision`s into `alerts` hypertable (status `active`) → enqueue notification.
- `POST /alerts/{id}/acknowledge` and `/resolve` (records `acknowledged_at/by`, `resolved_at/by`, computes `time_to_acknowledge_seconds`). State machine: `active → acknowledged → resolved`; or `active → escalated` (by Beat sweep when `auto_escalation_minutes` exceeded) → `acknowledged`. `false_positive` is a resolve sub-status feeding AI tuning later.
- Beat tasks: `missing_data_sweep` (hourly) and `escalation_sweep` (every minute).

**Testing**:
- `Integration: ingest a critical reading → evaluate_alerts → one active alert + notification enqueued`.
- `Integration: acknowledge → status acknowledged, time_to_acknowledge_seconds set`.
- `Integration: unacked critical past escalation window → escalation_sweep sets status escalated + notifies escalation provider`.
- `Integration: missing_data_sweep with no readings in window → missing-data alert`.

#### 4.4 — Notifications

**What**: Deliver alerts to care team via pluggable channels.

**Design**: `notifications/base.py` `Notifier.send(recipient, message, channel)`; implementations SMTP, Twilio-SMS (adapter), web-push. Routing config per org/severity. All sends recorded as audit + telemetry.

**Testing**:
- `Integration (mock SMTP): critical alert → email queued to on-call nurse`.
- `Integration (respx Twilio): SMS send → provider called with correct body; provider error → retried`.

---

## Phase 5: Care Team Dashboard (Clinician Web App)

### Purpose
Deliver the primary clinician-facing surface: patient list, trend charts, and the alert queue with acknowledgement — making the platform usable day-to-day. Built on the read APIs and continuous aggregates from earlier phases. Can be developed in parallel with Phase 6 (billing) once Phase 4 is done.

### Tasks

#### 5.1 — Read APIs for dashboard

**What**: Endpoints powering patient list, trends, and alert queue.

**Design**:
- `GET /patients?status=&risk_tier=&page=` → paginated list with latest-reading-per-type summary + open alert count (served from `observations_hourly` + active alerts; cached in Redis 30s).
- `GET /patients/{id}/observations?type=&from=&to=&resolution=hourly|daily|raw` → time-series for charts; resolution selects raw hypertable or a continuous aggregate.
- `GET /alerts?status=active&severity=&assigned_to=&page=` → alert queue sorted by severity then age.
- All wrapped with `audit_phi_access`.

**Testing**:
- `Integration: patient list filters by risk_tier and excludes other orgs`.
- `Integration: observations with resolution=daily reads observations_daily, raw reads hypertable`.
- `Integration: GET on a patient writes a view audit event`.

#### 5.2 — Next.js dashboard UI

**What**: Server-rendered clinician app: login, patient list, patient detail (trend charts + readings + alerts), alert queue.

**Design**:
- Routes: `/login`, `/patients`, `/patients/[id]`, `/alerts`. shadcn/ui components; Recharts line charts with threshold bands; severity-coloured alert queue with ack/resolve buttons (optimistic update). Auth via httpOnly cookie holding the access token; refresh on 401.
- Accessibility: WCAG AA colour contrast for severity (not colour-alone — include icons/labels).

**Testing**:
- `Component (Vitest): TrendChart renders threshold band and data points for a fixture series`.
- `E2E (Playwright): login → patient list visible → open patient → trend chart renders → acknowledge an alert → it leaves the active queue`.
- `E2E: nurse cannot see billing export nav item`.

---

## Phase 6: Billing & CPT Automation

### Purpose
Make RPM programmes economically viable by automating CMS time-tracking and CPT eligibility — a table-stakes feature and a common pain point. Tracks clinical time, counts qualifying data-days, evaluates code eligibility, and exports billing reports. Parallelisable with Phase 5.

### Tasks

#### 6.1 — Clinical time tracking

**What**: Capture care-team time spent per patient per calendar month (basis for 99457/99458/99470).

**Design**:
- `time_entries` table: `(id, patient_id, provider_id, programme_enrolment_id, started_at, ended_at, duration_seconds, activity_type, note)`. API `POST /patients/{id}/time` (manual entry) + automatic timers from dashboard interactions (start on patient-detail open, stop on close, capped + reviewable).
- Monthly rollup view `time_per_patient_month`.

**Testing**:
- `Unit: overlapping time entries for same provider → flagged/merged`.
- `Integration: two 12-min entries in a month → 24 min total in rollup`.

#### 6.2 — CPT eligibility engine

**What**: Determine which CPT codes a patient qualifies for in a billing period, per 2026 CMS rules.

**Design**:
- `domain/billing/cpt.py` pure functions evaluating each code's criteria from `data-model-suggestion` semantics + standards.md:
  - **99453**: one-time setup/education — eligible once when `enrolment.setup_completed`.
  - **99454**: device supply, ≥16 data-days in 30-day period (count distinct days with ≥1 valid reading from `observations_daily.first_reading_at`).
  - **99445** (2026): device supply, 2–15 data-days tier.
  - **99457**: first 20 min clinical management + interactive communication in the month.
  - **99458**: each additional 20 min.
  - **99470** (2026): first 10 min management + required patient interaction.
- `evaluate_period(patient_id, period) -> list[CptEligibility(code, eligible, met_criteria, missing_criteria, units)]`. Day-count uses continuous aggregates so it's cheap.
- Persist results to `billing_eligibility` keyed by `(patient_id, period_start, code)`.

**Testing**:
- `Unit: 16 data-days + setup complete → 99454 eligible, 99453 eligible once`.
- `Unit: 10 data-days → 99445 eligible, 99454 not`.
- `Unit: 45 min management + interaction → 99457 (1 unit) + 99458 (1 unit)`.
- `Unit: 20 min but no interactive communication logged → 99457 not eligible, missing_criteria names it`.
- `Fixture: golden-file billing scenarios in tests/fixtures/billing/ assert exact eligibility output`.

#### 6.3 — Billing reports & export

**What**: Generate per-patient and per-org billing reports and an export.

**Design**:
- Celery Beat `billing_rollup` (nightly + month-close) recomputes eligibility for open periods.
- `GET /billing/report?period=&org=` → JSON; `GET /billing/export?period=&format=csv` → CSV claim lines (`patient_mrn, cpt_code, units, period, data_days, management_minutes, eligible`). Scope `billing.export`, audited.

**Testing**:
- `Integration: month with mixed-eligibility patients → report rows match per-patient engine output`.
- `Integration: CSV export has one line per eligible code, headers correct, audit event written`.

---

## Phase 7: FHIR R4 Export & Standards Integration

### Purpose
Enable EHR interoperability — the integration differentiator. Expose patients and observations as standards-compliant FHIR R4 resources (PHD IG + LOINC) and a FHIR-conformant read API, satisfying the 21st Century Cures Act expectation. Foundation for SMART and CDS Hooks in Phase 9.

### Tasks

#### 7.1 — Canonical → FHIR R4 mapping

**What**: Convert internal entities to validated FHIR resources.

**Design**:
- `fhir/export.py` using `fhir.resources`: `to_fhir_patient(Patient) -> fhir.Patient`, `to_fhir_observation(obs) -> fhir.Observation` following the **FHIR PHD Implementation Guide** — correct LOINC `code`, UCUM `valueQuantity`, `category=vital-signs`, BP as a panel with two component observations, `device` reference, `status=final`, `effectiveDateTime=taken_at`. Also `Device`, `Practitioner`, `CarePlan` mappings.

**Testing**:
- `Unit: BP observation → FHIR panel resource with two components, LOINC 85354-9/8480-6/8462-4, validates against fhir.resources`.
- `Unit: glucose → valueQuantity mg/dL with UCUM unit, LOINC 2339-0`.
- `Fixture: generated resources validate against the FHIR R4 StructureDefinition (HAPI validator in CI, optional/real)`.

#### 7.2 — FHIR REST read API

**What**: A FHIR-conformant read endpoint for EHR pull integrations.

**Design**:
- `GET /fhir/Patient/{id}`, `GET /fhir/Observation?patient=&code=&date=ge..&date=le..` returning a FHIR `Bundle` (searchset) with paging links. Content negotiation `application/fhir+json`. CapabilityStatement at `/fhir/metadata`. Auth via SMART scopes (`patient/Observation.read`) — enforced in Phase 9, JWT-bearer until then.

**Testing**:
- `Integration: GET /fhir/Observation?patient=X&code=85354-9 → Bundle of BP panels, valid FHIR`.
- `Integration: date range filters correctly; paging links resolve`.
- `Integration: /fhir/metadata → valid CapabilityStatement listing supported resources`.

---

## Phase 8: AI-Assisted Dynamic Thresholds & Anomaly Detection

### Purpose
Deliver the project's flagship differentiator — per-patient adaptive alerting that reduces alarm fatigue, available to all deployments rather than locked behind enterprise tiers. Learns each patient's baseline and feeds the `DEVIATION` rule type and AI risk scores on alerts. Requires Phase 4 (engine) and Phase 3 (data).

### Tasks

#### 8.1 — Per-patient baseline estimation

**What**: Compute rolling statistical baselines per patient + observation type.

**Design**:
- `patient_baselines` table: `(patient_id, observation_type, mean, stddev, p05, p95, sample_count, window_days, computed_at)`.
- Celery Beat `recompute_baselines` (nightly): for each active patient/type with ≥N readings, compute robust statistics (median/MAD + mean/stddev) over a trailing window (default 30 days) from `observations_daily`, excluding artifact-flagged data. Insufficient data → fall back to population/programme defaults.

**Testing**:
- `Unit: baseline from a fixture series → correct mean/stddev/p05/p95`.
- `Unit: < min samples → returns fallback flag, uses programme default`.
- `Integration: nightly task populates baselines for active patients only`.

#### 8.2 — Dynamic threshold rule + anomaly scoring

**What**: Wire baselines into the `DEVIATION` rule and add an anomaly/risk score to alerts.

**Design**:
- `domain/alerting/dynamic.py`: `dynamic_threshold(baseline, k=deviation_stddev) -> (low, high)`; evaluation reuses the Phase 4 engine with computed bounds. Anomaly score = robust z-score mapped to [0,1]; written to `alerts.ai_risk_score`. Alert queue can sort by `ai_risk_score`.
- Feedback loop: alerts resolved as `false_positive` widen the patient's effective `k` over time (bounded), tightening when true positives confirmed.

**Testing**:
- `Unit: reading 3σ above baseline with k=2 → deviation alert, ai_risk_score high`.
- `Unit: reading within baseline ± k·σ → no alert`.
- `Unit: repeated false_positive resolutions → effective k increases (bounded)`.
- `Integration: patient with DEVIATION rule + baseline → ingest outlier → alert with ai_risk_score set`.

---

## Phase 9: SMART on FHIR & CDS Hooks

### Purpose
Make the platform embeddable inside the EHR — eliminating portal context-switching (the Rimidi model) and surfacing RPM signal at the point of care. Builds on Phase 7's FHIR layer and Phase 2's OAuth.

### Tasks

#### 9.1 — SMART App Launch v2

**What**: Implement SMART EHR launch + standalone launch so the dashboard can run embedded.

**Design**:
- `fhir/smart.py`: EHR-launch and standalone-launch sequences per SMART App Launch v2 — OAuth 2.0 authorization-code + **PKCE** (RFC 6749/7519), `launch` + `patient` context, granular scopes (`patient/Observation.read`, `launch/patient`). `/smart/.well-known/smart-configuration` metadata. Backend-services JWT auth for server-to-server.
- The Next.js app gains a `/launch` route that initiates the flow and renders the patient-scoped dashboard.

**Testing**:
- `Integration: launch → authorize → token with patient context; scopes enforced on /fhir/* (patient/Observation.read cannot read other patients)`.
- `Integration: PKCE code_verifier mismatch → token request rejected`.
- `Integration: smart-configuration document valid and lists supported scopes`.

#### 9.2 — CDS Hooks service

**What**: Expose a CDS Hooks v2.0 service firing RPM summary cards at `patient-view`.

**Design**:
- `fhir/cds_hooks.py`: `GET /cds-services` discovery + `POST /cds-services/rpm-summary`. On `patient-view`, return cards: latest readings + 7-day trend summary, open critical alerts, and (if AI enabled) a generated risk note. JWT-bearer service auth. Cards link back to the SMART app for detail.

**Testing**:
- `Integration: GET /cds-services → discovery lists rpm-summary with patient-view hook`.
- `Integration: POST patient-view with FHIR context → cards array with summary + alert info, valid CDS Hooks shape`.
- `Integration: patient with a critical open alert → a warning-indicator card`.

---

## Phase 10: Generative AI Summaries & CGM Programmes

### Purpose
Cut clinician documentation time (the Validic differentiator) and complete diabetes-programme support. Adds LLM-generated progress notes/narrative summaries and richer CGM analytics. Requires Phases 3, 4, 8.

### Tasks

#### 10.1 — Generative progress notes

**What**: Produce structured EHR-ready narrative summaries of a monitoring period.

**Design**:
- `ai/summaries.py`: `generate_summary(patient_id, period) -> Summary`. Assembles a structured context (period stats from continuous aggregates, alert history, time tracked, adherence/data-days) and calls the provider-abstracted `llm` client with a templated prompt:
  - System: *"You are a clinical documentation assistant. Summarise this remote monitoring period for a physician progress note. Use only the supplied data. Do not invent values. Output sections: Monitoring Overview, Notable Findings, Adherence, Recommendation flags. Flag any reading the clinician should review."*
  - User: structured JSON of the period.
- Output stored in `clinical_notes` (`status=draft`, requires clinician sign-off — never auto-final, per the Cures Act CDS exemption requiring clinician review). `POST /patients/{id}/summaries` triggers; `POST /summaries/{id}/sign` finalises and can write back as a FHIR `DocumentReference`.

**Testing**:
- `Integration (mock LLM): generate_summary → draft note with required sections, references real period stats`.
- `Unit: prompt context never includes another patient's data`.
- `Integration: note starts as draft; sign → final + audit event; cannot edit after sign`.
- `Guard test: with llm_provider=disabled → endpoint returns 501, no external call`.

#### 10.2 — CGM analytics & time-in-range

**What**: Diabetes-programme views built on the daily aggregate's glucose buckets.

**Design**:
- `GET /patients/{id}/cgm/summary?period=` → Time-in-Range (%), GMI (glucose management indicator), coefficient of variation, very-low/low/in-range/high/very-high distribution — computed from `observations_daily` glucose buckets. Surface in dashboard as the standard AGP-style summary.

**Testing**:
- `Unit: TIR computed from bucket counts matches hand calc; GMI formula correct`.
- `Integration: CGM summary endpoint returns correct distribution for a fixture week`.

---

## Phase 11: Patient Mobile App

### Purpose
Close the loop with patients — device pairing, readings display, reminders — feeding the ingestion pipeline directly. Requires Phase 3 (ingestion) and Phase 2 (auth). Parallelisable with Phases 5–10 after Phase 3.

### Tasks

#### 11.1 — Auth, pairing & reading sync

**What**: React Native app: patient login, BLE/HealthKit/Health Connect device pairing, reading upload.

**Design**:
- Patient OAuth (PKCE) against `/auth`. Pairing flow registers a `patient_device`. Reads from **HealthKit** (iOS) / **Health Connect** (Android) and BLE Health Device Profile devices, batches to `POST /ingest/observations`. Offline queue with retry.

**Testing**:
- `Integration (mock API): paired device readings POST to /ingest with correct schema`.
- `E2E (Detox, optional/real device): pair a BP cuff → take reading → appears in patient history`.
- `Unit: offline queue persists and flushes on reconnect`.

#### 11.2 — Readings display, education & reminders

**What**: Patient-facing trends, condition education content, and reminder notifications.

**Design**: Read-only trend views (own data only, enforced by patient-scoped token); push reminders driven by server-side adherence checks (missed data-days). Education content keyed by enrolled programme/condition.

**Testing**:
- `Integration: patient token can read only own observations (other patient → 403)`.
- `Integration: missed reading day → reminder push enqueued`.

---

## Phase 12: Hardening, Compliance & Deployment

### Purpose
Bring the platform to a deployable, auditable, compliance-aligned state: security hardening, SBOM, operational tooling, OpenAPI publication, and packaged deployment. Required before any real-world pilot.

### Tasks

#### 12.1 — Security & compliance hardening

**What**: Implement and document HIPAA/NIST technical safeguards end-to-end.

**Design**:
- TLS enforced everywhere; HSTS. Rate limiting (Redis) on auth + ingest. Secrets via env/secret store, never in DB plaintext. Map controls to NIST SP 800-53 families (AC/AU/SC/IA) in `docs/architecture.md`. Confirm pgcrypto on all PHI columns + volume encryption documented. Session/token TTLs reviewed. Coordinated vulnerability disclosure policy + `SECURITY.md`.
- `docs/risk-management.md` finalised (ISO 14971 hazard table for the alert engine, IEC 62304 Class B traceability matrix linking requirements → code → tests).

**Testing**:
- `Integration: unauthenticated request to any PHI route → 401; expired token → 401`.
- `Integration: rate limit exceeded on /auth/token → 429`.
- `Integration: audit trail exists for every PHI read/export across a representative E2E flow`.
- `Security review: dependency scan + SBOM generated in CI (pip-audit / syft)`.

#### 12.2 — OpenAPI, observability & packaging

**What**: Publish the API contract and ship deployable artifacts.

**Design**:
- Export `docs/openapi.json` (FastAPI) in CI; validate as OpenAPI 3.1. Prometheus `/metrics`, structlog JSON logs, OpenTelemetry traces. Finalise `docker-compose.yml` (prod profile) + Helm chart with secrets, persistent volumes, backup notes. Seed/migration entrypoint. `docs/architecture.md` deployment guide (self-hosted, cloud, hybrid).

**Testing**:
- `CI: openapi.json validates against OpenAPI 3.1 schema`.
- `Integration: /metrics exposes ingestion + alert counters`.
- `E2E: fresh docker compose up → migrate → seed → login → ingest → alert → dashboard shows it → billing report → FHIR export (full smoke flow)`.
- `CI: docker image builds; Helm chart lints (helm lint)`.

---

## Phase Summary & Dependencies

```
Phase 1: Foundation & Data Layer        ─── required by everything
   │
Phase 2: Identity, Auth & RBAC          ─── requires 1
   │
Phase 3: Device Ingestion               ─── requires 1, 2
   │
Phase 4: Alert Engine (thresholds)      ─── requires 3
   ├── Phase 5: Care Team Dashboard      ─── requires 4 (parallel with 6)
   ├── Phase 6: Billing & CPT            ─── requires 3, 4 (parallel with 5)
   └── Phase 7: FHIR R4 Export           ─── requires 1, 3 (parallel with 5, 6)
        │
        ├── Phase 8: AI Dynamic Thresholds ─── requires 3, 4 (parallel with 7)
        └── Phase 9: SMART + CDS Hooks     ─── requires 7, 2
             │
        Phase 10: GenAI Summaries + CGM    ─── requires 3, 4, 8 (10.1 also uses 9 for write-back)
        Phase 11: Patient Mobile App       ─── requires 2, 3 (parallel with 5–10)
             │
Phase 12: Hardening, Compliance & Deploy   ─── requires all
```

**Parallelism opportunities:**
- After Phase 4: Phases 5 (dashboard), 6 (billing), 7 (FHIR) proceed concurrently.
- Phase 8 (AI thresholds) can run alongside 7.
- Phase 11 (mobile) can start as soon as Phase 3 is done and run alongside 5–10.

---

## Definition of Done (per phase)

A phase is complete only when all of the following hold:

1. All tasks implemented and merged behind a feature branch.
2. All unit and integration tests pass (`pytest`); frontend tests pass where applicable (`vitest`, `playwright`).
3. Linting and formatting pass (`ruff check`, `ruff format --check`; `eslint`/`prettier` for web/mobile).
4. Type checking passes (`mypy --strict`, `pyright`; `tsc --noEmit`).
5. Alembic migrations created, reversible, and applied cleanly against a fresh TimescaleDB (verified in CI with a testcontainers/service DB).
6. Docker image builds; `docker compose up` brings the affected services healthy.
7. The phase's feature works end-to-end against the running stack.
8. New config options documented in `.env.example` and `docs/architecture.md`.
9. New/changed API endpoints appear in the generated `docs/openapi.json`; FHIR endpoints validate against R4.
10. PHI-touching code paths write audit events; new PHI columns are encrypted.
11. For alert-engine changes (Phases 4, 8): the IEC 62304 traceability matrix and ISO 14971 hazard table in `docs/risk-management.md` are updated.
