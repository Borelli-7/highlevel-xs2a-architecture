# openFinance API Framework XS2A v2 — High-Level Architecture

> **Based on:** Berlin Group openFinance API Framework v2.3 (16 January 2026)  
> **Specification:** 7 OpenAPI specs | 45 endpoints | 1,110 schemas  
> **Evolution:** NextGenPSD2 XS2A v1 → openFinance API Framework v2  

---

## Architecture Overview

```mermaid
flowchart LR
    %% ═══════════════════════════════════════════════════════════════
    %% EXTERNAL ACTORS
    %% ═══════════════════════════════════════════════════════════════
    subgraph ACTORS["External Actors"]
        direction TB
        TPP["🏢 TPP&lt;br/&gt;&lt;i&gt;Third Party Provider&lt;br/&gt;NCA-regulated&lt;br/&gt;PSD2 eIDAS cert&lt;/i&gt;"]
        CLIENT["🏭 CLIENT&lt;br/&gt;&lt;i&gt;Corporate / FinTech&lt;br/&gt;Contract-based&lt;br/&gt;Non-PSD2 eIDAS&lt;/i&gt;"]
    end

    %% ═══════════════════════════════════════════════════════════════
    %% API GATEWAY LAYER
    %% ═══════════════════════════════════════════════════════════════
    subgraph API_LAYER["API Layer"]
        direction TB
        API_COMPLIANCE["COMPLIANCE API&lt;br/&gt;&lt;i&gt;PSD2-mandated endpoints&lt;/i&gt;"]
        API_PREMIUM["PREMIUM API&lt;br/&gt;&lt;i&gt;Contract-based endpoints&lt;/i&gt;"]
    end

    %% ═══════════════════════════════════════════════════════════════
    %% VOP GATEWAY
    %% ═══════════════════════════════════════════════════════════════
    VOP["VOP&lt;br/&gt;&lt;i&gt;Verification&lt;br/&gt;of Payee&lt;/i&gt;"]

    %% ═══════════════════════════════════════════════════════════════
    %% COMPLIANCE SERVICES ZONE
    %% ═══════════════════════════════════════════════════════════════
    subgraph COMPLIANCE_ZONE["Compliance Services — PSD2 Mandated"]
        direction TB
        CONSENT["Consent&lt;br/&gt;Management"]
        AIS["AIS&lt;br/&gt;&lt;i&gt;Account Information&lt;/i&gt;"]
        PIIS["PIIS&lt;br/&gt;&lt;i&gt;Confirmation of Funds&lt;/i&gt;"]
        PIS["PIS&lt;br/&gt;&lt;i&gt;Payment Initiation&lt;/i&gt;"]
        SECURITY["Security&lt;br/&gt;&lt;i&gt;SCA &amp; Auth&lt;/i&gt;"]
        PUSH["Push-Notification&lt;br/&gt;&lt;i&gt;Resource Status&lt;/i&gt;"]
    end

    %% ═══════════════════════════════════════════════════════════════
    %% PREMIUM SERVICES ZONE
    %% ═══════════════════════════════════════════════════════════════
    subgraph PREMIUM_ZONE["Premium Services — Implemented On Demand"]
        direction TB
        XPIS["XPIS&lt;br/&gt;&lt;i&gt;Extended Payments&lt;/i&gt;"]
        XAIS["XAIS&lt;br/&gt;&lt;i&gt;Extended AIS&lt;/i&gt;"]
        RTP["RTP&lt;br/&gt;&lt;i&gt;Request to Pay&lt;/i&gt;"]
        MANDATE["Mandate&lt;br/&gt;&lt;i&gt;Direct Debit Auth&lt;/i&gt;"]
        PAIS["Push AIS&lt;br/&gt;&lt;i&gt;Push Account Info&lt;/i&gt;"]
        DOC["Document&lt;br/&gt;&lt;i&gt;Postal Services&lt;/i&gt;"]
    end

    %% ═══════════════════════════════════════════════════════════════
    %% SPI & ASPSP
    %% ═══════════════════════════════════════════════════════════════
    SPI["SPI&lt;br/&gt;&lt;i&gt;Service Provider&lt;br/&gt;Interface&lt;/i&gt;"]

    ASPSP["🏦 ASPSP&lt;br/&gt;&lt;i&gt;Account Servicing PSP&lt;/i&gt;"]

    %% ═══════════════════════════════════════════════════════════════
    %% CONNECTIONS — Primary Flow
    %% ═══════════════════════════════════════════════════════════════
    TPP -->|"HTTPS + eIDAS&lt;br/&gt;PSD2 QWAC"| API_COMPLIANCE
    CLIENT -->|"HTTPS + eIDAS&lt;br/&gt;Contract cert"| API_PREMIUM
    CLIENT -.->|"Also accesses"| API_COMPLIANCE

    API_COMPLIANCE --> VOP
    API_COMPLIANCE --> COMPLIANCE_ZONE
    API_PREMIUM --> VOP
    API_PREMIUM --> PREMIUM_ZONE

    VOP --> PIS

    %% DEPEND relationships (solid)
    AIS -->|"DEPEND"| CONSENT
    PIIS -->|"DEPEND"| CONSENT

    %% EXTEND relationships (dashed)
    SECURITY -.->|"EXTEND"| AIS
    SECURITY -.->|"EXTEND"| PIS
    SECURITY -.->|"EXTEND"| PIIS
    PUSH -.->|"EXTEND"| AIS
    PUSH -.->|"EXTEND"| PIS

    %% Service to SPI
    COMPLIANCE_ZONE --> SPI
    PREMIUM_ZONE --> SPI
    SPI --> ASPSP
```

---

## v1 → v2 Evolution: Why openFinance?

| Dimension | XS2A v1 (NextGenPSD2) | openFinance v2 |
|-----------|----------------------|----------------|
| **Scope** | PSD2 only | PSD2 + GDPR + premium services |
| **Clients** | TPP only (NCA-regulated) | TPP + Corporate/FinTech clients |
| **Access model** | Regulatory right | Regulatory + Contract-based |
| **Certificate** | PSD2 eIDAS QWAC only | Any eIDAS certificate (PSD2 or general) |
| **Services** | AIS, PIS, PIIS | + XPIS, XAIS, RTP, Mandate, Push AIS, Document, VOP, UAM |
| **Architecture** | Monolithic API | Dual-tier (Compliance + Premium) |
| **Notification** | Polling only | Push notifications (ASPSP→Client) |
| **Pricing** | Free (regulatory) | Price models for premium services |
| **Onboarding** | NCA registration | API onboarding with price list signing |

---

## Component Descriptions

### External Actors

| Actor | Access | Certificate | Relationship |
|-------|--------|-------------|-------------|
| **TPP** (Third Party Provider) | Compliance API (PSD2 right) | PSD2 eIDAS QWAC/QSeal | Regulated by NCA |
| **CLIENT** (Corporate/FinTech) | Premium API + Compliance API | General eIDAS certificate | Contract with ASPSP |

### API Layer — Dual Tier

#### Compliance API
PSD2-mandated access endpoints. Any registered TPP has the regulatory right to call these:

| Service | Endpoints | Spec File |
|---------|-----------|-----------|
| AIS | `/v2/accounts/*` | `BG_oFA_AIS_Version_2.3` |
| PIS | `/v2/payments/*` | `BG_oFA_PIS_Version_2.3` |
| PIIS | `/v2/funds-confirmations/*` | `BG_oFA_PIIS_Version_2.3` |
| Consent | `/v2/consents/*` | `BG_oFA_Consent_Version_2.1` |
| Signing Baskets | `/v2/signing-baskets/*` | `BG_oFA_BASK_Version_2.3` |

#### Premium API
Contract-based access endpoints. Requires ASPSP-Client agreement and potentially pricing:

| Service | Description | Spec Document |
|---------|-------------|---------------|
| XPIS (Extended Payments) | Fund reservations, flexible execution, recurring with adapted amounts | oFA-IG-XPIS v2.1 |
| XAIS (Extended AIS) | Non-payment accounts: cards, loans, savings, securities, statements | oFA-IG-XAIS v2.2 |
| Push AIS | Push account entries, balances, incoming RTPs to client | oFA-IG-PAIS v2.2 |
| RTP (Request to Pay) | Messaging service to request payment from debtor + e-invoice | oFA-IG-RTP v2.1 |
| Mandate | Authorise direct debit mandates via API | oFA-IG-Man v2.0 |
| Document Services | Post documents to PSU mailboxes | oFA-IG-Doc v1.0 |
| VOP | Verification of Party name/identification | oFA-IG-VOP v1.1 |
| Admin/Discovery | Onboarding, price models, API discovery | oFA-IG-Adm v1.1 |

### VOP — Verification of Payee

A gateway service positioned between the API layer and core services:
- Verifies beneficiary identity (name + IBAN) before payment execution
- Returns: `MATCH`, `NEAR_MATCH`, `NO_MATCH`
- Can be used in inter-PSP sphere (ASPSP↔ASPSP) or client-facing (TPP→ASPSP)
- Integrated into PIS flow: payment can proceed only after VOP confirmation

### Compliance Services (PSD2-Mandated)

#### Consent Management
Central consent registry serving both AIS and PIIS:
- AIS and PIIS **DEPEND** on Consent (cannot operate without valid consent)
- Consent types: Detailed, Global, Bank-Offered
- Lifecycle: `received` → `valid` → `expired` / `terminatedByTPP` / `revokedByPSU`
- Consent API is a standalone spec (`BG_oFA_Consent_Version_2.1`)

#### AIS (Account Information Service)
- Transaction lists, balances, account details, standing orders
- Addressable vs. accessible accounts distinction
- **DEPENDS ON** Consent (consent-id required in headers)
- **EXTENDED BY** Security (SCA authorisation)
- **EXTENDED BY** Push-Notification (status updates pushed to client)

#### PIS (Payment Initiation Service)
- Payment products: SEPA credit, instant SEPA, cross-border, target-2
- Types: single, bulk, periodic, future-dated
- SCA approach driven (Redirect/OAuth2/Decoupled/Embedded)
- **EXTENDED BY** Security (SCA for payment authorisation)
- **EXTENDED BY** Push-Notification (payment status pushed to client)

#### PIIS (Confirmation of Funds)
- Binary: funds available or not
- **DEPENDS ON** Consent (dedicated CoF consent required)
- **EXTENDED BY** Security

#### Security (Cross-Cutting)
Standalone security service extending all core services:
- SCA orchestration (4 approaches: Redirect, OAuth2, Decoupled, Embedded)
- eIDAS certificate validation
- Request signing (JWS)
- Token management
- Protocol-level security measures

#### Push-Notification (Cross-Cutting)
Resource status notification extending AIS and PIS:
- ASPSP pushes status changes to API Client's notification URL
- Client registers via headers: `Client-Notification-URI`, `Client-Notification-Content-Preferred`
- Endpoint: `POST /Client-Notification-URL` (ASPSP→Client, reverse direction)
- Optional feature — ASPSP may ignore registration
- Covers: payment status, consent status, signing basket status

### Premium Services (On-Demand)

Services implemented by ASPSP on a contract basis, beyond PSD2 regulation:

```
┌─────────────────────────────────────────────────────────────────────────┐
│  SERVICE IMPLEMENTED ON DEMAND                                          │
│                                                                         │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐   │
│  │   XPIS   │ │   XAIS   │ │   RTP    │ │ Mandate  │ │ Push AIS │   │
│  │ Extended │ │ Extended │ │ Request  │ │  Direct  │ │  Push    │   │
│  │ Payments │ │   AIS    │ │  to Pay  │ │  Debit   │ │  Events  │   │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘ └──────────┘   │
│                                                                         │
│  ┌──────────┐ ┌──────────┐ ┌──────────────────────┐                   │
│  │ Document │ │   UAM    │ │  Admin / Discovery   │                   │
│  │ Services │ │ User Acc │ │  Onboarding, Pricing │                   │
│  └──────────┘ └──────────┘ └──────────────────────┘                   │
└─────────────────────────────────────────────────────────────────────────┘
```

### SPI — Service Provider Interface
Bank-side adapter translating openFinance API calls to the ASPSP's core banking system.

### ASPSP (Account Servicing Payment Service Provider)
The bank/financial institution hosting accounts, processing payments, and performing SCA.

---

## Service Relationship Diagram

```mermaid
flowchart TD
    %% Core services with relationships
    CONSENT["Consent Management"]
    AIS["AIS"]
    PIS["PIS"]
    PIIS["PIIS"]
    SECURITY["Security"]
    PUSH["Push-Notification"]

    %% DEPEND (solid arrows - required dependency)
    AIS ==>|"DEPEND&lt;br/&gt;Requires valid consent"| CONSENT
    PIIS ==>|"DEPEND&lt;br/&gt;Requires CoF consent"| CONSENT

    %% EXTEND (dashed arrows - enhances with capability)
    SECURITY -.->|"EXTEND&lt;br/&gt;SCA auth"| AIS
    SECURITY -.->|"EXTEND&lt;br/&gt;SCA auth"| PIS
    SECURITY -.->|"EXTEND&lt;br/&gt;SCA auth"| PIIS
    PUSH -.->|"EXTEND&lt;br/&gt;Status push"| AIS
    PUSH -.->|"EXTEND&lt;br/&gt;Status push"| PIS
```

---

## Push Notification Flow

```mermaid
sequenceDiagram
    participant Client as API Client (TPP/Corporate)
    participant API as openFinance API
    participant ASPSP as 🏦 ASPSP

    Client->>API: POST /v2/payments/sepa-credit-transfers&lt;br/&gt;[Client-Notification-URI: https://client.com/notify]
    API->>ASPSP: Process payment initiation
    ASPSP-->>API: 201 Created {paymentId, status: RCVD}
    API-->>Client: 201 Created

    Note over ASPSP: Payment processing...&lt;br/&gt;Status changes: RCVD → PDNG → ACSC

    ASPSP->>Client: POST /Client-Notification-URL&lt;br/&gt;{paymentId, transactionStatus: "ACSC"}
    Client-->>ASPSP: 200 OK (acknowledged)
```

---

## Compliance vs. Premium Access Patterns

```mermaid
flowchart LR
    subgraph ACCESS["Access Decision"]
        direction TB
        Q1{"Who is calling?"}
        Q2{"PSD2 service?"}
        Q3{"Contract in place?"}
    end

    Q1 -->|"TPP (NCA-regulated)"| Q2
    Q1 -->|"Client (Corporate)"| Q3

    Q2 -->|"Yes: AIS/PIS/PIIS"| COMP["✅ Compliance API&lt;br/&gt;Regulatory right"]
    Q2 -->|"No: Extended service"| Q3

    Q3 -->|"Yes"| PREM["✅ Premium API&lt;br/&gt;Contract-based"]
    Q3 -->|"No"| DENY["❌ Access Denied"]
```

---

## Legend

| Symbol | Meaning |
|--------|---------|
| **━━ Solid arrow** | Primary data flow / DEPEND relationship |
| **┄┄ Dashed arrow** | EXTEND relationship / cross-cutting concern |
| **═══ Double arrow** | Strong dependency (service cannot operate without) |
| 🟦 Blue | External actors (TPP, Client) |
| 🟩 Green | Compliance API Layer |
| 🟪 Purple | Premium API Layer |
| 🟧 Orange | Compliance Services |
| 🟨 Yellow | Cross-cutting (Security, Push-Notification) |
| ⬜ Gray | SPI / ASPSP |

---

*Diagram generated from Berlin Group openFinance API Framework v2.3 specification (January 2026)*
