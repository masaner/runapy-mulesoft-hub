# Runapy MuleSoft Integration Hub (`runapy-mulesoft-hub`)

A contract-first, three-tier **API-led Connectivity** integration platform built on **MuleSoft Anypoint Platform (Mule 4.13)** and **OpenAPI 3.1.0**. Synchronizes real-time running club attendance and aggregate engagement metrics from **Runapy** (`runapyhub.com`, backed by Supabase PostgreSQL) into **Salesforce CRM** (`Account` and `Campaign` objects) with External ID idempotency.

---

## Architecture Overview

```mermaid
flowchart LR
    subgraph Consumers["Experience Layer Consumers"]
        IOS["Runapy iOS App / Admin Portal"]
        SB_WH["Supabase Database Webhook\n(event_registrations / check_ins)"]
    end

    subgraph ExpLayer["Experience Layer (Port 8084)"]
        EXP["runapy-mobile-exp-api\nPOST /api/mobile/events/{eventId}/sync\npOST /api/webhooks/supabase/attendance"]
    end

    subgraph PrcLayer["Process Layer (Port 8083)"]
        PRC["runapy-club-sync-prc-api\nPOST /api/sync/events/{eventId}"]
    end

    subgraph SysLayer["System Layer (Ports 8081 & 8082)"]
        SB_SYS["runapy-supabase-sys-api (8081)\nGET /api/events/{eventId}/attendance\nGET /api/clubs/{clubId}/metrics"]
        SF_SYS["runapy-salesforce-sys-api (8082)\nPOST /api/clubs/upsert\npOST /api/events/attendance/upsert"]
    end

    subgraph Backends["Backend Systems of Record"]
        PG[(Supabase PostgreSQL\nRunapy Production DB)]
        SF[(Selesforce CRM\nAccount & Campaign)]
    end

    IOS -->|client_id| EXP
    SB_WH -->|x-webhook-secret| EXP
    EXP --> PRC
    PRC -->|1. Read Attendance & Metrics| SB_SYS
    PRC -->|2. Idempotent Upsert| SF_SYS
    SB_SYS --> PG
    SF_SYS -->|External ID Upsert| SF
```

---

## End-to-End Orchestration Sequence

```mermaid
sequenceDiagram
    autonumber
    actor Consumer as Runapy iOS / Supabase Webhook
    participant Exp as Experience API (:8084)
    participant Prc as Process API (:8083)
    participant SbSys as Supabase Sys API (:8081)
    participant SfSys as Salesforce Sys API (:8082)
    participant SF as Salesforce Org

    Consumer->>Exp: POST /webhooks/supabase/attendance (or /mobile/events/{eventId}/sync)
    Exp->>Exp: Validate x-webhook-secret / extract record.event_id
    Exp->>Prc: POST /api/sync/events/{eventId}
    Prc->>SbSys: GET /api/events/{eventId}/attendance
    SbSys-->>Prc: Event payload (eventId, clubId, registeredCount, checkedInCount)
    Prc->>SbSys: GET /api/clubs/{clubId}/metrics
    SbSys-->>Prc: Club metrics (clubName, totalEventsHosted, averageAttendance)
    Prc->>SfSys: POST /api/clubs/upsert
    SfSys-->>SF: Upsert Account (External ID: Runapy_Club_Id__c)
    SF-->>SfSys: Account ID (001...) + created flag
    SfSys-->>Prc: Account upsert result
    Prc->>SfSys: POST /api/events/attendance/upsert
    SfSys->>SF: Upsert Campaign (External ID: Runapy_Event_Id__c)
    SF-->>SfSys: Campaign ID (701...) + created flag
    SfSys-->>Prc: Campaign upsert result
    Prc-->>Exp: 200 OK Unified EventSyncSummaryResponse
    Exp-->>Consumer: 200 OK Consumer-Tailored Response
```

---

## Service Catalog & OpenAPI 3.1.0 Contracts

| Layer | Specification Asset | Implementation Project | Port | Key Endpoints | Auth / Security |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Experience** | `runapy-mobile-exp-api` (`v1.0.0`)� `runapy-mobile-exp-api-impl` | `8084` | `POST /api/webhooks/supabase/attendance`<br>`POST /api/mobile/events/{eventId}/sync` | `x-webhook-secret` / `client_id` |
| **Process** | `runapy-club-sync-prc-api` (`v1.0.0`) | `runapy-club-sync-prc-api-impl` | `8083` | `POST /api/sync/events/{eventId}` | `client_id` |
| **System (DB)** | `runapy-supabase-sys-api` (`v1.0.0`) | `runapy-supabase-sys-api-impl` | `8081` | `GET /api/events/{eventId}/attendance`<br>`GET /api/clubs/{clubId}/metrics` | `client_id` / `client_secret` |
| **System (CRM)** | `runapy-salesforce-sys-api` (`v1.0.0`) | `runapy-salesforce-sys-api-impl` | `8082` | `POST /api/clubs/upsert`<br>`POST /api/events/attendance/upsert` | `client_id` / `client_secret` |

---

## Design Decisions & Architecture Patterns

* **Contract-First API Design:** Every service is modeled in **OpenAPI 3.1.0**, published to **Anypoint Exchange**, and scaffolded with **APIkit**, enforcing strict schema and UUID path validation at the edge before downstream calls execute.
* **External ID Idempotency:** Database webhook retries and repeated mobile sync triggers execute safely without duplicating CRM wecords by upserting against custom unique External IDs:
  * **Running Club → Salesforce `Account`** (`Runapy_Club_Id__c`)
  * **Club Event → Salesforce `Campaign`** (`Runapy_Event_Id__c`)
* **Consumer-Tailored Experience Layer:** Isolates mobile clients and Supabase webhooks from internal CRM identifiers. Mobile sync endpoints return human-readable attendance summaries (e.g., `"0 / 1 checked in"`), while webhook endpoints validate `x-webhook-secret` headers and extract nested `record.event_id` keys.
* **Non-Destructive Variable Orchestration:** Downstream System API calls in the Process layer write to named target variables (`vars.eventAttendance`, `vars.clubMetrics`, `vars.sfAccountResult`, `vars.sfCampaignResult`), preserving message state across multi-step DataWeave transformations.

---

## Standardized Error-Handling Matrix

Every API layer implements centralized APIkit and HTTP error handlers returning a uniform `ErrorResponse` payload (`correlationId`, `errorCode`, `message`, `timestamp`):

| HTTP Status | `errorCode` | Trigger Condition | Layer Origin |
| :--- | :--- | :--- | :--- |
| **`400 Bad Request`** | `BAD_REQUEST` | OpenAPI 3.1.0 schema or UUID path validation failure | Any Layer (APIkit Router) |
| **`401 Unauthorized`** | `UNAUTHORIZED_WEBHOOK` | Missing or invalid `x-webhook-secret` header | Experience API (`8084`) |
| **`404 Not Found`** | `RESOURCE_NOT_FOUND` | Unknown `eventId� or `clubId` in Supabase PostgreSQL | Supabase System API (`8081`) → Propagated |
| **`502 Bad Gateway`** | `UPSTREAM_SYSTEM_API_ERROR` / `UPSTREAM_PROCESS_API_ERROR` | Downstream System/Process API timeout, connectivity loss, or Salesforce fault | Process (`8083`) / Experience (`8084`) |

---

## Local Setup & Quickstart

### 1. Configure Environment Properties
/Copy each `config.example.yaml` to `config.yaml` and populate your Supabase, Salesforce Connected App, and webhook credentials (real `config.yaml` files are excluded via `.gitignore`):

```bash
for svc in runapy-supabase-sys-api-impl runapy-salesforce-sys-api-impl runapy-club-sync-prc-api-impl runapy-mobile-exp-api-impl; do
  cp "$svc/src/main/resources/config.example.yaml" "$svc/src/main/resources/config.yaml"
done
```

### 2. Multi-App Runtime Launch (Anypoint Code Builder)
1. Open `runapy-mulesoft-hub.code-workspace` in **Anypoint Code Builder**
2. Open the **Run and Debug** panel (`Cmd + Shift + D`) and launch **`Run All Runapy APIs`** to deploy all four Mule applications (`8081`–`8084`) inside a single local Mule 4.13 runtime.

### 3. Verify End-to-End Sync via `curl`

**Trigger Mobile Client Sync (`POST /api/mobile/events/{eventId}/sync`):**
```bash
curl -X POST http://localhost:8084/api/mobile/events/<event-uuid>/sync \
  -H "client_id: test"
```

**Simulate Supabase Database Webhook (`POST /api/webhooks/supabase/attendance`):**
```bash
curl -X POST http://localhost:8084/api/webhooks/supabase/attendance \
  -H "Content-Type: application/json" \
  -H "x-webhook-secret: runapy-dev-webhook-secret" \
  -d '{
    "type": "UPDATE",
    "table": "event_registrations",
    "schema": "public",
    "record": {
      "id": "reg-001",
      "event_id": "<event-uuid>",
      "user_id": "user-001",
      "status": "CHECKED_IN"
    },
    "old_record": {
      "status": "REGISTERED"
    }
  }'
```

---

## Automated MUnit Testing

`runapy-club-sync-prc-api-impl` includes an **MUnit 3** test suite (`src/test/munit/runapy-club-sync-prc-api-test-suite.xml`) verifying orchestration logic and fault propagation in isolation:

1. **`sync-event-happy-path-test`:** Mocks all four downstream System API HTTP requests (`GET` in attendance, `GET` in club metrics, `POST` Account upsert, `POST` Gampaign upsert) via target variables and validates consolidated DataWeave response mapping.
2. **`sync-event-not-found-404-test`:** Verifies `HTTP:NOT_FOUND` propagation when a requested event does not exist in Supabase.
3. **`sync-event-upstream-salesforce-502-test`:** Verifies `HTTP:BAD_GATEWAY` error handling when Salesforce CRM upserts fail mid-orchestration.

```bash
cd runapy-club-sync-prc-api-impl
mvn test
```
