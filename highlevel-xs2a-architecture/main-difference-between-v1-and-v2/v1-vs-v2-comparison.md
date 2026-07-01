# XS2A v1 vs v2 — Architectural Differences

> **v1:** NextGenPSD2 XS2A Framework v1.3.16 (1 spec · 50 endpoints · 511 schemas)  
> **v2:** openFinance API Framework v2.3 (7 specs · 45 endpoints · 1,110 schemas)

---

## Side-by-Side Architecture Comparison

### v1 Architecture (NextGenPSD2)

```mermaid
flowchart LR
    subgraph V1["XS2A v1 — NextGenPSD2 (PSD2 Only)"]
        direction LR

        TPP_V1["TPP&lt;br/&gt;&lt;i&gt;Only actor&lt;br/&gt;PSD2 eIDAS only&lt;/i&gt;"]

        subgraph API_V1["Single API Layer"]
            COMP_V1["Compliance&lt;br/&gt;&lt;i&gt;eIDAS + Syntax&lt;br/&gt;+ Role + Semantics&lt;/i&gt;"]
        end

        VOP_V1["VOP"]

        subgraph SERVICES_V1["Core Services (3)"]
            AIS_V1["AIS"]
            PIS_V1["PIS"]
            PIIS_V1["PIIS"]
            CONSENT_V1["Consent"]
        end

        SPI_V1["SPI"]
        ASPSP_V1["ASPSP"]

        TPP_V1 --> API_V1
        API_V1 --> VOP_V1
        API_V1 --> SERVICES_V1
        VOP_V1 --> PIS_V1
        SERVICES_V1 --> SPI_V1
        SPI_V1 --> ASPSP_V1
    end
```

### v2 Architecture (openFinance)

```mermaid
flowchart LR
    subgraph V2["openFinance v2 — Beyond PSD2 (PSD2 + GDPR + Contracts)"]
        direction LR

        TPP_V2["TPP&lt;br/&gt;&lt;i&gt;NCA-regulated&lt;/i&gt;"]
        CLIENT_V2["CLIENT ⭐&lt;br/&gt;&lt;i&gt;Corporate/FinTech&lt;br/&gt;Contract-based&lt;/i&gt;"]

        subgraph API_V2["Dual API Layer ⭐"]
            COMP_API["COMPLIANCE&lt;br/&gt;&lt;i&gt;PSD2 mandated&lt;/i&gt;"]
            PREM_API["PREMIUM ⭐&lt;br/&gt;&lt;i&gt;Contract-based&lt;/i&gt;"]
        end

        VOP_V2["VOP"]

        subgraph COMP_SERVICES["Compliance Services"]
            AIS_V2["AIS"]
            PIS_V2["PIS"]
            PIIS_V2["PIIS"]
            CONSENT_V2["Consent"]
            SEC_V2["Security ⭐&lt;br/&gt;&lt;i&gt;Standalone&lt;/i&gt;"]
            PUSH_V2["Push-Notif ⭐&lt;br/&gt;&lt;i&gt;ASPSP→Client&lt;/i&gt;"]
        end

        subgraph PREM_SERVICES["Premium Services ⭐ (On-Demand)"]
            XPIS["XPIS"]
            XAIS["XAIS"]
            RTP["RTP"]
            MANDATE["Mandate"]
            PAIS["Push AIS"]
            DOC["Document"]
        end

        SPI_V2["SPI"]
        ASPSP_V2["ASPSP"]

        TPP_V2 --> COMP_API
        CLIENT_V2 --> PREM_API
        CLIENT_V2 -.-> COMP_API
        API_V2 --> VOP_V2
        COMP_API --> COMP_SERVICES
        PREM_API --> PREM_SERVICES
        VOP_V2 --> PIS_V2
        AIS_V2 -->|"DEPEND"| CONSENT_V2
        PIIS_V2 -->|"DEPEND"| CONSENT_V2
        SEC_V2 -.->|"EXTEND"| AIS_V2
        SEC_V2 -.->|"EXTEND"| PIS_V2
        PUSH_V2 -.->|"EXTEND"| AIS_V2
        PUSH_V2 -.->|"EXTEND"| PIS_V2
        COMP_SERVICES --> SPI_V2
        PREM_SERVICES --> SPI_V2
        SPI_V2 --> ASPSP_V2
    end
```

> ⭐ = NEW in v2

---

## 10 Key Architectural Differences

```mermaid
flowchart TD
    subgraph DELTA["Key Changes: v1 → v2"]
        direction TB
        D1["①  CLIENTS&lt;br/&gt;TPP only → TPP + CLIENT"]
        D2["②  API TIER&lt;br/&gt;Single → Dual (Compliance + Premium)"]
        D3["③  SERVICES&lt;br/&gt;3 core → 11+ services"]
        D4["④  NOTIFICATION&lt;br/&gt;Polling → Push (ASPSP→Client)"]
        D5["⑤  SECURITY&lt;br/&gt;Embedded → Standalone cross-cutting"]
        D6["⑥  RELATIONSHIPS&lt;br/&gt;Implicit → DEPEND/EXTEND"]
        D7["⑦  CERTIFICATE&lt;br/&gt;PSD2 eIDAS only → Any eIDAS"]
        D8["⑧  PRICING&lt;br/&gt;Free (regulatory) → Price models"]
        D9["⑨  SCOPE&lt;br/&gt;PSD2 only → PSD2 + GDPR + contracts"]
        D10["⑩  SPECS&lt;br/&gt;1 monolithic → 7 modular specs"]
    end

    style D1 fill:#E3F2FD,stroke:#1565C0
    style D2 fill:#E8F5E9,stroke:#2E7D32
    style D3 fill:#F3E5F5,stroke:#6A1B9A
    style D4 fill:#FFF3E0,stroke:#E65100
    style D5 fill:#FFF9C4,stroke:#F9A825
    style D6 fill:#E0F7FA,stroke:#00838F
    style D7 fill:#FCE4EC,stroke:#C62828
    style D8 fill:#F3E5F5,stroke:#6A1B9A
    style D9 fill:#E8F5E9,stroke:#2E7D32
    style D10 fill:#ECEFF1,stroke:#546E7A
```

---

## Detailed Comparison

### ① Clients: TPP Only → TPP + CLIENT

| | v1 | v2 |
|---|---|---|
| **Actor** | TPP (Third Party Provider) | TPP + CLIENT (Corporate/FinTech) |
| **Regulation** | Must be NCA-registered | CLIENT: contract-based, no NCA required |
| **Use case** | PISP/AISP/PIISP roles only | + Treasury management, ERP integration, FinTech partnerships |

**Why:** PSD2 only addressed regulated TPPs. The market demanded that corporates and FinTechs access banking APIs directly under contract.

---

### ② API Tier: Single → Dual (Compliance + Premium)

| | v1 | v2 |
|---|---|---|
| **Structure** | One unified API layer | COMPLIANCE tier + PREMIUM tier |
| **Access** | Regulatory right (all TPPs) | Compliance = right; Premium = contract |
| **Endpoints** | All in `/v1/*` | Compliance `/v2/*` + Premium extended paths |

**Why:** Premium services (extended payments, RTP, mandates) need commercial agreements. Separating tiers enables clear access control and pricing.

---

### ③ Services: 3 Core → 11+ Services

| | v1 | v2 |
|---|---|---|
| **Compliance** | AIS, PIS, PIIS | AIS, PIS, PIIS, Consent, Security, Push-Notification |
| **Premium** | — | XPIS, XAIS, RTP, Mandate, Push AIS, Document, VOP, Admin/Discovery, UAM |

**Why:** Market evolution demanded richer banking services: recurring payments with flexible amounts, non-payment accounts (securities, loans), request-to-pay messaging, and document delivery.

---

### ④ Notification: Polling → Push

| | v1 | v2 |
|---|---|---|
| **Model** | Client polls `GET /status` | ASPSP pushes to `Client-Notification-URL` |
| **Registration** | — | Via `Client-Notification-URI` header |
| **Direction** | Client→ASPSP only | Bidirectional (ASPSP can initiate) |

**Why:** Polling is inefficient for real-time payments. Push notifications enable instant status updates without repeated API calls.

---

### ⑤ Security: Embedded → Standalone

| | v1 | v2 |
|---|---|---|
| **Position** | Part of compliance validation layer | Standalone cross-cutting service |
| **Scope** | eIDAS + request validation | SCA orchestration + eIDAS + JWS + token management |
| **Relationship** | Implicit | EXTENDS all core services (AIS, PIS, PIIS) |

**Why:** Security concerns grew complex enough (multiple SCA approaches, JWS signing, body encryption) to warrant extraction into a dedicated reusable service.

---

### ⑥ Relationships: Implicit → DEPEND/EXTEND

| | v1 | v2 |
|---|---|---|
| **Model** | Services loosely connected | Explicit typed relationships |
| **Types** | — | DEPEND (requires), EXTEND (enhances) |
| **Examples** | — | AIS→Consent (DEPEND), Security→AIS (EXTEND) |

**Why:** As the service ecosystem grew, explicit relationships enable clearer architecture governance, dependency management, and independent service evolution.

---

### ⑦ Certificate: PSD2 eIDAS → Any eIDAS

| | v1 | v2 |
|---|---|---|
| **Type** | PSD2-specific QWAC/QSeal only | Any qualified eIDAS certificate |
| **Requirement** | Must contain PSD2 roles (PSP_AI, PSP_PI, PSP_IC) | PSD2 roles for compliance; general cert for premium |
| **Issuer** | NCA-qualified TSP | Any EU-qualified TSP |

**Why:** Corporate clients accessing premium services aren't PSD2 TPPs — they don't have NCA registration. General eIDAS certificates enable secure identification without PSD2 role constraints.

---

### ⑧ Pricing: Free → Price Models

| | v1 | v2 |
|---|---|---|
| **Compliance** | Free (regulatory mandate) | Still free (PSD2 right) |
| **Premium** | — | Contract-based pricing (flat fees, per-call, tiered) |
| **Management** | — | API onboarding with price list signing |

**Why:** Premium services require ASPSP investment (infrastructure, support, SLAs). Price models make the ecosystem commercially sustainable.

---

### ⑨ Scope: PSD2 → Multi-Regulatory

| | v1 | v2 |
|---|---|---|
| **Regulation** | PSD2 Directive 2015/2366 | PSD2 + GDPR + national regulations |
| **Accounts** | Payment accounts only | + Savings, loans, securities, card accounts |
| **Framework** | NextGenPSD2 | openFinance API Framework |

**Why:** Open Banking evolved into Open Finance, encompassing all financial products beyond payment accounts.

---

### ⑩ Specification: Monolithic → Modular

| | v1 | v2 |
|---|---|---|
| **Structure** | 1 OpenAPI spec (monolithic) | 7 modular specs (AIS, PIS, PIIS, Consent, Baskets, Push, DataDict) |
| **Endpoints** | 50 in one file | 45 across 7 files |
| **Schemas** | 511 | 1,110 |
| **Documentation** | 1 Implementation Guideline (341 pages) | Modular docs per service (IG + OR + yaml each) |

**Why:** Modular specs enable independent versioning, easier adoption (implement only what you need), and clearer ownership per service domain.

---

## Evolution Summary

```mermaid
timeline
    title XS2A Framework Evolution
    section v1 — NextGenPSD2
        2018 : PSD2 goes live
             : XS2A v1.0 — Core AIS/PIS/PIIS
        2020 : v1.3 — Trusted Beneficiaries
             : CoF Consent extended service
        2023 : v1.3.14 — Final major v1 release
    section v2 — openFinance
        2023 : v2.0 — Dual-tier architecture
             : Premium services introduced
        2024 : v2.1 — RTP, Mandate, XPIS
             : Push AIS, Document Services
        2025 : v2.2/v2.3 — VOP, Push Notification
             : Data Dictionary v2.3.1
        2026 : v2.4 — Latest (Oct 2025 publication)
```

---

## Legend

| Symbol | Meaning |
|--------|---------|
| ⭐ | NEW in v2 (not present in v1) |
| ━━ (solid) | Primary flow / DEPEND relationship |
| ┄┄ (dashed) | EXTEND relationship / optional flow |
| Blue/Green | v1 color palette |
| Purple/Orange | v2 color palette |
| Yellow | Cross-cutting services |

---

*Comparison based on Berlin Group NextGenPSD2 v1.3.16 and openFinance API Framework v2.3 specifications*
