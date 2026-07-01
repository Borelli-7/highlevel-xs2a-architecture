# NextGenPSD2 XS2A Framework v1 — High-Level Architecture

> **Based on:** Berlin Group NextGenPSD2 XS2A Implementation Guidelines v1.3.16  
> **Specification:** 50 API endpoints | 511 schemas | 4 SCA approaches  
> **Standard:** PSD2 Directive (EU) 2015/2366

---

## Architecture Overview

```mermaid
flowchart LR
    %% ═══════════════════════════════════════════════════════════════
    %% ACTORS
    %% ═══════════════════════════════════════════════════════════════
    PSU["🧑 PSU<br/><i>Payment Service User</i>"]

    subgraph TPP_ZONE["TPP Zone"]
        direction TB
        TPP["TPP<br/><i>Third Party Provider</i>"]
        PISP["PISP"]
        AISP["AISP"]
        PIISP["PIISP"]
    end

    %% ═══════════════════════════════════════════════════════════════
    %% XS2A PLATFORM
    %% ═══════════════════════════════════════════════════════════════
    subgraph XS2A_PLATFORM["XS2A Platform — PSD2 Compliant Interface"]
        direction TB

        subgraph API_LAYER["API Layer — RESTful Endpoints"]
            direction LR
            EP_PIS["/v1/payments/*<br/>11 endpoints"]
            EP_AIS["/v1/accounts/*<br/>8 endpoints"]
            EP_CONSENT["/v1/consents/*<br/>9 endpoints"]
            EP_COF["/v2/consents/confirmation-of-funds/*<br/>7 endpoints"]
            EP_SB["/v1/signing-baskets/*<br/>6 endpoints"]
        end

        subgraph COMPLIANCE["Compliance & Validation Layer"]
            direction LR
            EIDAS["eIDAS Certificate<br/>Validation"]
            SYNTAX["Request Syntax<br/>Validation"]
            ROLE["TPP Role<br/>Verification"]
            SEMANTIC["Semantic<br/>Checks"]
        end

        subgraph VOP_LAYER["VOP — Verification of Payee"]
            VOP["Party Verification<br/><i>Verify beneficiary before<br/>payment execution</i>"]
        end

        subgraph CORE_SERVICES["Core Business Services"]
            direction TB
            subgraph AIS_BOX["AIS — Account Information Service"]
                AIS["Account Data Access<br/><i>Balances, Transactions,<br/>Account Details</i>"]
                CONSENT["Consent Management<br/><i>Create, Read, Delete,<br/>Authorise Consents</i>"]
            end
            subgraph PIS_BOX["PIS — Payment Initiation Service"]
                PIS["Payment Initiation<br/><i>Single, Bulk, Periodic<br/>Payments</i>"]
            end
            subgraph PIIS_BOX["PIIS — Confirmation of Funds"]
                PIIS["Fund Availability<br/>Confirmation"]
                CONSENT_PIIS["Consent on PIIS<br/><i>CoF Consent Lifecycle</i>"]
            end
        end

        subgraph SCA_LAYER["SCA — Strong Customer Authentication"]
            direction LR
            REDIRECT["Redirect SCA"]
            OAUTH["OAuth2 SCA"]
            DECOUPLED["Decoupled SCA"]
            EMBEDDED["Embedded SCA"]
        end
    end

    %% ═══════════════════════════════════════════════════════════════
    %% SPI & ASPSP
    %% ═══════════════════════════════════════════════════════════════
    subgraph SPI_LAYER["SPI — Service Provider Interface"]
        SPI["Bank-Side Adapter<br/><i>Maps XS2A calls to<br/>ASPSP core banking</i>"]
    end

    subgraph ASPSP_ZONE["ASPSP Zone"]
        ASPSP["ASPSP<br/><i>Account Servicing PSP</i><br/>(The Bank)"]
    end

    %% ═══════════════════════════════════════════════════════════════
    %% CONNECTIONS
    %% ═══════════════════════════════════════════════════════════════
    PSU -->|"Initiates action"| TPP
    PSU -.->|"SCA Auth<br/>(Redirect/Decoupled)"| ASPSP

    TPP -->|"HTTPS/REST<br/>+ eIDAS QWAC"| API_LAYER
    API_LAYER -->|"Validate request"| COMPLIANCE
    COMPLIANCE -->|"Route to service"| VOP_LAYER
    COMPLIANCE -->|"Route to service"| CORE_SERVICES
    VOP_LAYER -->|"Verified payee"| PIS
    CORE_SERVICES -->|"Delegate to bank"| SPI
    SPI -->|"Core Banking API"| ASPSP

    SCA_LAYER -.->|"Cross-cutting"| CORE_SERVICES

    %% TPP Role connections
    PISP -.-> EP_PIS
    AISP -.-> EP_AIS
    PIISP -.-> EP_COF
```

---

## Detailed Component Descriptions

### 1. PSU (Payment Service User)
The end-user (individual or corporate) who owns the bank account and authorises access to their data or payment execution through Strong Customer Authentication (SCA).

### 2. TPP Zone (Third Party Providers)

| Role | PSD2 Article | Purpose |
|------|-------------|---------|
| **PISP** (Payment Initiation Service Provider) | Art. 66 | Initiates payments on behalf of the PSU |
| **AISP** (Account Information Service Provider) | Art. 67 | Reads account information with PSU consent |
| **PIISP** (Payment Instrument Issuing Service Provider) | Art. 65 | Checks availability of funds on PSU account |

### 3. API Layer — RESTful Endpoints

The externally-facing REST interface exposing **50 endpoints** across 5 service groups:

| Endpoint Group | Methods | Description |
|---------------|---------|-------------|
| `/v1/payments/{payment-product}` | POST, GET, DELETE | Payment initiation, status, cancellation |
| `/v1/accounts` | GET | Account list, balances, transactions |
| `/v1/consents` | POST, GET, DELETE | AIS consent lifecycle |
| `/v2/consents/confirmation-of-funds` | POST, GET, DELETE, PUT | CoF consent lifecycle |
| `/v1/signing-baskets` | POST, GET, PUT, DELETE | Batch authorisation |

### 4. Compliance & Validation Layer

Every incoming request is validated against 4 checks before reaching business logic:

```
┌─────────────────────────────────────────────────────────────────────┐
│  1. eIDAS Certificate   →  Verify QWAC/QSeal certificate validity  │
│  2. Request Syntax      →  Validate JSON/XML against OpenAPI spec  │
│  3. TPP Role Check      →  Confirm TPP has required PSD2 role      │
│  4. Semantic Validation →  Business rule pre-checks                │
└─────────────────────────────────────────────────────────────────────┘
```

**Failure responses:** `401 Unauthorized`, `400 Bad Request`, `403 Forbidden`

### 5. VOP — Verification of Payee

A dedicated service that verifies the payment beneficiary **before** payment execution:
- Receives party verification requests (name, IBAN, agent)
- Returns match codes: `MATCH`, `NEAR_MATCH`, `NO_MATCH`
- Enables TPPs to warn PSUs about potential fraud before committing payments

### 6. Core Business Services

#### AIS (Account Information Service)
- **Account Data Access:** Read account list, balances, transaction history
- **Consent Management:** Full consent lifecycle (create → authorise → read → delete)
- Consent types: Detailed, Global, Bank-Offered

#### PIS (Payment Initiation Service)
- Initiate single payments, bulk payments, periodic payments
- Supports multiple payment products: `sepa-credit-transfers`, `instant-sepa-credit-transfers`, `cross-border-credit-transfers`
- Payment status tracking and cancellation

#### PIIS (Confirmation of Funds)
- Binary response: funds available or not
- Requires dedicated CoF consent from PSU
- Used by card-issuing TPPs to verify fund sufficiency

### 7. SCA — Strong Customer Authentication

Four approaches available (ASPSP decides which to support):

| Approach | Flow | PSU Interaction |
|----------|------|-----------------|
| **Redirect** | TPP → ASPSP webpage → back to TPP | PSU authenticates on bank's site |
| **OAuth2** | Authorization Code Grant flow | PSU authenticates via OAuth consent screen |
| **Decoupled** | ASPSP sends push notification | PSU authenticates on bank's mobile app |
| **Embedded** | Credentials passed through API | PSU enters credentials at TPP (least common) |

### 8. SPI — Service Provider Interface

The bank-side adapter layer that:
- Translates standardised XS2A API calls into the ASPSP's proprietary core banking system calls
- Handles internal account lookups, balance checks, and payment processing
- Returns standardised responses back through the XS2A platform

### 9. ASPSP (Account Servicing Payment Service Provider)

The bank or financial institution that:
- Holds PSU accounts
- Processes payments
- Provides account data
- Performs SCA authentication
- Manages consent records

---

## Request Flow — Step by Step

```mermaid
sequenceDiagram
    participant PSU as 🧑 PSU
    participant TPP as TPP (PISP/AISP/PIISP)
    participant API as API Layer
    participant COMP as Compliance
    participant SCA as SCA Engine
    participant SVC as Core Service
    participant SPI as SPI Adapter
    participant ASPSP as 🏦 ASPSP

    PSU->>TPP: 1. Initiate action (e.g., "Pay €50 to Bob")
    TPP->>API: 2. POST /v1/payments/sepa-credit-transfers<br/>[eIDAS QWAC certificate attached]
    API->>COMP: 3. Forward for validation
    COMP->>COMP: 4a. Validate eIDAS cert
    COMP->>COMP: 4b. Check request syntax
    COMP->>COMP: 4c. Verify TPP role = PISP
    COMP->>COMP: 4d. Semantic validation
    COMP-->>TPP: ❌ 401/400/403 if validation fails
    COMP->>SVC: 5. Route to PIS
    SVC->>SCA: 6. Trigger SCA (Redirect example)
    SCA->>TPP: 7. Return scaRedirect URL
    TPP->>PSU: 8. Redirect PSU to bank
    PSU->>ASPSP: 9. PSU authenticates (SCA)
    ASPSP->>TPP: 10. Redirect back with auth code
    TPP->>API: 11. GET /v1/payments/{paymentId}/status
    SVC->>SPI: 12. Execute payment
    SPI->>ASPSP: 13. Core banking call
    ASPSP-->>SPI: 14. Payment executed ✓
    SPI-->>SVC: 15. Confirmation
    SVC-->>API: 16. Status: ACSC (AcceptedSettlementCompleted)
    API-->>TPP: 17. 200 OK {transactionStatus: "ACSC"}
    TPP-->>PSU: 18. "Payment successful!"
```

---

## Consent Lifecycle (AIS)

```mermaid
stateDiagram-v2
    [*] --> received: POST /v1/consents
    received --> valid: SCA Authorised
    received --> rejected: SCA Failed / Expired
    valid --> valid: GET /v1/accounts/* (data access)
    valid --> expired: validUntil date reached
    valid --> terminatedByTPP: DELETE /v1/consents/{id}
    valid --> revokedByPSU: PSU revokes at ASPSP
    expired --> [*]
    terminatedByTPP --> [*]
    revokedByPSU --> [*]
    rejected --> [*]
```

---

## SCA Decision Tree

```mermaid
flowchart TD
    START["TPP sends request"] --> CHECK{"ASPSP-SCA-Approach?"}
    CHECK -->|"REDIRECT"| R["Redirect PSU to<br/>ASPSP auth page"]
    CHECK -->|"OAUTH2"| O["OAuth2 Authorization<br/>Code Grant"]
    CHECK -->|"DECOUPLED"| D["ASPSP pushes auth<br/>request to PSU app"]
    CHECK -->|"EMBEDDED"| E["TPP collects PSU<br/>credentials via API"]
    R --> AUTH["PSU Authenticates"]
    O --> AUTH
    D --> AUTH
    E --> AUTH
    AUTH --> DONE["Authorisation Complete<br/>→ Service Execution"]
```

---

## Legend

| Symbol | Meaning |
|--------|---------|
| Solid arrow (→) | Primary data flow / API call |
| Dashed arrow (⇢) | Cross-cutting concern or optional flow |
| Blue zone | TPP / External actors |
| Green zone | XS2A Platform (API + Compliance) |
| Orange zone | Security & Compliance |
| Purple zone | Core Business Services |
| Gray zone | SPI / ASPSP (Bank infrastructure) |

---

*Diagram generated from Berlin Group NextGenPSD2 XS2A Framework v1.3.16 specification (2025-11-27)*
