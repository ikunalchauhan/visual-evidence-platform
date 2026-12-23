<div align="center">

# ◈ VIEP
### Visual Intelligence & Evidence Platform

**Collect. Protect. Understand. Act.**

A secure evidence workspace evolving into an intelligence platform for organisations that handle sensitive documents and digital media.

![Project](https://img.shields.io/badge/Project-VIEP-5B5BD6?style=for-the-badge)
![First Product](https://img.shields.io/badge/First_Product-Secure_Deal_Room-0E7490?style=for-the-badge)
![Stage](https://img.shields.io/badge/Stage-Product_Development-D97706?style=for-the-badge)
![Java](https://img.shields.io/badge/Java-21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.x-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)

**From scattered files to structured, secure and actionable evidence.**

</div>

---

## 01 · The idea

Organisations exchange important documents and media every day. But evidence collection is often spread across email attachments, messaging applications, shared-drive links and manually maintained spreadsheets.

```mermaid
flowchart LR
    A["Email attachments"] --> E["Scattered files"]
    B["Messaging apps"] --> E
    C["Shared-drive links"] --> E
    D["Manual spreadsheets"] --> F["Manual tracking"]
    E --> G["Repeated follow-ups"]
    F --> G
    G --> H["Delayed review and limited visibility"]
```

VIEP aims to bring the evidence lifecycle into one controlled environment.

### The product in one view

```mermaid
flowchart LR
    A["COLLECT"] --> B["PROTECT"]
    B --> C["ORGANISE"]
    C --> D["UNDERSTAND"]
    D --> E["ACT"]
    A --- A1["Client uploads"]
    B --- B1["Access and encryption"]
    C --- C1["Rooms and evidence"]
    D --- D1["Search and intelligence"]
    E --- E1["Review and workflows"]
```

---

## 02 · First product — Secure Deal Room

**Secure Deal Room** is the first product planned for VIEP: a dedicated workspace for professional firms to request confidential information from clients, track submissions and review evidence.

| Customer segment | Example use case |
|---|---|
| **Chartered Accountancy firms** | Collect financial statements, tax records, invoices and supporting documents. |
| **Law firms** | Collect contracts, correspondence, identity documents and matter-related evidence. |
| **Financial and business advisory firms** | Gather information for due diligence, valuations and transactions. |
| **Professional service firms** | Standardise recurring collection of sensitive client information. |

These are target segments for customer discovery and validation, not claims of existing customers.

### End-to-end business workflow

```mermaid
flowchart TD
    A["Firm creates organisation workspace"] --> B["Team member creates a Deal Room"]
    B --> C["Add client and evidence checklist"]
    C --> D["Send restricted invitation link"]
    D --> E["Client opens secure upload portal"]
    E --> F["Client submits requested files"]
    F --> G["System records upload and metadata"]
    G --> H["Firm reviews received and missing items"]
    H --> I["Authorised team reviews evidence"]
    I --> J["Room is closed or retained under policy"]
```

### What the customer gets

| Capability | Business value |
|---|---|
| Client-specific Deal Rooms | Evidence stays connected to the right client or matter. |
| Evidence checklists | Clear requests and fewer avoidable follow-ups. |
| Restricted client links | External contributors can submit without full account onboarding, subject to policy. |
| Submission tracking | Staff can see what has arrived and what is outstanding. |
| Role-based permissions | Access is aligned with team responsibilities. |
| Audit history | Important actions become easier to review. |
| Expiry and revocation | Access can be ended when no longer required. |
| Retention workflows | Evidence follows a defined lifecycle. |

---

## 03 · System architecture

The architecture is designed around a **modular monolith** for the core business application, with isolated workers for asynchronous processing when needed. This keeps the first product practical to build and operate without blocking future scale.

### High-level architecture

```mermaid
flowchart TB
    subgraph USERS["USERS"]
        FIRM["Firm team"]
        CLIENT["External client"]
        ADMIN["Platform administrator"]
    end

    subgraph EXPERIENCE["PRESENTATION LAYER"]
        CONSOLE["Firm web console<br/>React and TypeScript"]
        PORTAL["Client upload portal<br/>React and TypeScript"]
    end

    subgraph EDGE["APPLICATION EDGE"]
        HTTPS["HTTPS and API entry"]
        AUTH["Authentication and token validation"]
        RATE["Rate limiting"]
    end

    subgraph CORE["VIEP CORE - JAVA 21 / SPRING BOOT"]
        ORG["Organisation and membership"]
        ROOM["Deal Room and checklist"]
        EVIDENCE["Evidence and upload"]
        ACCESS["Authorisation and policy"]
        AUDIT["Audit and retention"]
        STORAGE["Storage orchestration"]
    end

    subgraph DATA["DATA AND OBJECT STORAGE"]
        DB[("PostgreSQL<br/>Business records")]
        OBJ[("S3 or MinIO<br/>Original evidence")]
        REDIS[("Redis<br/>Optional cache")]
    end

    subgraph WORKERS["ASYNC PROCESSING - AUTHORISED MODE ONLY"]
        QUEUE[["Durable job queue"]]
        WORKER["Isolated processing workers"]
        MEDIA["Media and document processing"]
        INDEX[("Search index or vectors")]
    end

    FIRM --> CONSOLE
    CLIENT --> PORTAL
    ADMIN --> CONSOLE
    CONSOLE --> HTTPS
    PORTAL --> HTTPS
    HTTPS --> AUTH --> RATE
    RATE --> ORG
    RATE --> ROOM
    RATE --> EVIDENCE
    RATE --> ACCESS
    RATE --> AUDIT
    EVIDENCE --> STORAGE
    ORG --> DB
    ROOM --> DB
    EVIDENCE --> DB
    ACCESS --> DB
    AUDIT --> DB
    STORAGE --> OBJ
    CORE -.-> REDIS
    EVIDENCE -.->|"Approved processing request"| QUEUE
    QUEUE --> WORKER --> MEDIA
    MEDIA --> OBJ
    MEDIA --> INDEX
    WORKER --> DB
```

<sub>Conceptual target architecture. Components and integrations are planned; this diagram does not represent a fully implemented deployment.</sub>

### Architecture responsibilities

| Component | Responsibility |
|---|---|
| React applications | Firm console and external client portal. |
| Spring Boot core | Business rules, APIs, identity integration, permissions and workflow orchestration. |
| PostgreSQL | Organisations, memberships, rooms, checklists, policies and audit references. |
| S3 / MinIO | Original evidence and derived artefacts. |
| Redis | Optional short-lived cache and rate-limiting support. |
| Durable queue | Dispatch background work independently of HTTP requests. |
| Processing workers | Perform authorised document and media processing in isolated environments. |
| Search layer | Support text, metadata and later semantic retrieval when justified. |

### Core backend domain boundaries

```mermaid
flowchart TB
    subgraph BUSINESS["BUSINESS DOMAINS"]
        ID["Identity"]
        ORG["Organisation"]
        MEMBER["Membership"]
        ROOM["Deal Room"]
        CLIENT["Client Portal"]
        EVID["Evidence"]
        FLOW["Workflow"]
    end

    subgraph TRUST["TRUST AND GOVERNANCE"]
        SEC["Security and authorisation"]
        ENC["Encryption and key management"]
        AUD["Audit"]
        RET["Retention and destruction"]
    end

    subgraph PLATFORM["PLATFORM CAPABILITIES"]
        UP["Upload"]
        STORE["Storage"]
        PROC["Processing"]
        INTEL["Intelligence"]
        SEARCH["Search"]
        NOTIFY["Notifications"]
    end

    ID --> ORG
    ORG --> MEMBER
    MEMBER --> ROOM
    CLIENT --> ROOM
    ROOM --> EVID
    EVID --> UP
    UP --> STORE
    EVID --> FLOW
    SEC --- BUSINESS
    ENC --- EVID
    AUD --- BUSINESS
    RET --- EVID
    STORE --> PROC --> INTEL --> SEARCH
    FLOW --> NOTIFY
```

These are logical ownership boundaries. They do not imply that every domain must become a separate microservice.

---

## 04 · Secure upload and evidence lifecycle

A file is not just an object in a bucket. It is evidence connected to a room, a request, an uploader, access policy and activity history.

### Upload sequence

```mermaid
sequenceDiagram
    autonumber
    actor Client
    participant Portal as Client Portal
    participant API as VIEP API
    participant DB as PostgreSQL
    participant Store as Object Storage
    participant Audit as Audit Service

    Client->>Portal: Open restricted invitation
    Portal->>API: Validate invitation and room access
    API->>DB: Check room, expiry and permissions
    DB-->>API: Access decision
    API-->>Portal: Upload authorisation
    Portal->>Store: Upload using scoped permission
    Store-->>Portal: Upload result
    Portal->>API: Confirm upload and submit metadata
    API->>DB: Save evidence record
    API->>Audit: Record upload event
    API-->>Portal: Upload receipt and status
    Portal-->>Client: Show submission confirmation
```

<sub>Illustrative flow. The exact upload protocol, metadata commit and reconciliation strategy will be defined and tested during implementation.</sub>

### Evidence lifecycle

```mermaid
stateDiagram-v2
    [*] --> Requested
    Requested --> Uploading
    Uploading --> Submitted
    Uploading --> Failed
    Failed --> Uploading
    Submitted --> UnderReview
    UnderReview --> Accepted
    UnderReview --> RequiresAttention
    RequiresAttention --> Submitted
    Accepted --> Retained
    Retained --> EligibleForDeletion
    EligibleForDeletion --> Deleted
```

A lifecycle state is a business status. It must not be confused with proof of authenticity or legal admissibility.

---

## 05 · Two security modes

Confidentiality and server-side intelligence have different requirements. VIEP separates these modes rather than making an inaccurate claim that both provide the same zero-knowledge guarantee.

```mermaid
flowchart TB
    FILE["Evidence submitted by customer"] --> CHOICE{"Customer-selected evidence mode"}

    CHOICE --> CONF["CONFIDENTIAL EVIDENCE MODE"]
    CHOICE --> INTEL["INTELLIGENCE-ENABLED MODE"]

    CONF --> ENC["Encrypt in client application"]
    ENC --> CIPHER["Store ciphertext"]
    CIPHER --> KEY["Keys controlled by authorised users"]
    KEY --> VIEW["Authorised client-side decryption"]

    INTEL --> POLICY["Explicit processing authorisation"]
    POLICY --> WORKER["Isolated processing worker"]
    WORKER --> EXTRACT["OCR, classification and media analysis"]
    EXTRACT --> DERIVED["Store derived outputs separately"]
    DERIVED --> REVIEW["Authorised review and audit"]
```

| Confidential Evidence Mode | Intelligence-enabled Evidence Mode |
|---|---|
| Client-side encryption before upload. | Plaintext available to approved processing workers. |
| Platform stores ciphertext and limited metadata. | Processing creates separate derived outputs. |
| Server cannot perform ordinary analysis on ciphertext. | OCR, extraction and AI analysis can be enabled with authorisation. |
| Key recovery and revocation are critical. | Worker isolation and output governance are critical. |
| No server-side malware scanning of plaintext. | Malware scanning may be possible within the authorised processing boundary. |

**Important:** intelligence-enabled processing does not have the same zero-knowledge property as confidential mode. The platform must state clearly which mode applies to each evidence item or workspace.

### Evidence trust model

| Evidence type | Meaning |
|---|---|
| Original evidence | Submitted source bytes and available source information. |
| Integrity information | Checksums, timestamps and recorded custody-related events. |
| Derived evidence | Previews, extracted text, converted media, frames and AI outputs. |
| Verified observations | Findings reviewed and confirmed by an authorised human. |

A checksum helps detect byte-level changes against a known value. It does not independently prove source identity, truthfulness or an entire chain of custody.

---

## 06 · Evidence intelligence pipeline

The long-term VIEP direction includes processing multiple media types. These capabilities are not part of the initial Secure Deal Room release.

```mermaid
flowchart TB
    INGEST["Evidence ingestion"] --> ROUTER{"Identify media type"}

    ROUTER --> DOC["Documents"]
    ROUTER --> IMG["Images"]
    ROUTER --> AUD["Audio"]
    ROUTER --> VID["Video"]

    DOC --> OCR["OCR and text extraction"]
    IMG --> VISION["Image metadata and visual analysis"]
    AUD --> SPEECH["Speech-to-text and audio analysis"]
    VID --> FRAMES["Frame extraction and scene analysis"]

    OCR --> NORMAL["Normalised metadata and derived outputs"]
    VISION --> NORMAL
    SPEECH --> NORMAL
    FRAMES --> NORMAL

    NORMAL --> SEARCH["Search and retrieval"]
    SEARCH --> REVIEW["Human review and verification"]
    REVIEW --> ACTION["Reports, timelines and workflows"]
```

| Media | Future capabilities |
|---|---|
| Documents | OCR, text extraction, classification and structured field extraction. |
| Images | Metadata extraction, object detection, image similarity and annotations. |
| Audio | Transcription and timestamped text. |
| Video | Frame extraction, scene summaries and timestamped observations. |
| Cross-media | Search, evidence collections, timelines and human-reviewed findings. |

AI-generated outputs must remain distinguishable from original evidence and human-verified observations.

---

## 07 · Technology direction

| Layer | Proposed technology | Responsibility |
|---|---|---|
| Frontend | React, TypeScript, Tailwind CSS | Firm console and client portal |
| Backend | Java 21, Spring Boot | Business rules and APIs |
| Business database | PostgreSQL | Organisations, rooms, permissions and workflow state |
| Object storage | Amazon S3; MinIO for local development | Original evidence and derived files |
| Cache | Redis, where justified | Short-lived state and rate limiting |
| Async processing | Durable queue or message broker | Background work |
| Media processing | FFmpeg and isolated workers | Preview generation and media extraction |
| Intelligence | Python workers and selected managed services | OCR, classification and multimodal analysis |
| Search | PostgreSQL initially; OpenSearch or vector search when justified | Retrieval |
| Observability | OpenTelemetry, Prometheus and Grafana | Metrics, traces and operational visibility |
| Testing | JUnit 5, Mockito, AssertJ, Testcontainers, MockMvc, Playwright and k6 | Unit, integration, E2E and load testing |
| Delivery | Docker, GitHub Actions and Terraform | Repeatable builds and infrastructure |

**Database direction:** the existing storage foundation uses MongoDB for file metadata. PostgreSQL is proposed as the primary database for the new business domain because organisations, memberships, rooms, permissions and workflow state have relational constraints. A migration or coexistence plan must be designed before implementation.

---

## 08 · Roadmap

The roadmap is a proposed sequence. Version labels may change as customer discovery and engineering work reveal what should be prioritised.

<details open>
<summary><strong>Stage I — Foundation and security · v0.8 to v0.12</strong></summary>

| Version | Focus | Intended outcome |
|---|---|---|
| `v0.7.0` | Existing storage foundation | Documented storage, metadata and analytics capabilities |
| `v0.8.0` | Repository stabilisation | Security cleanup, reliability fixes, tests and CI |
| `v0.9.0` | Domain and architecture | Business model, database design, API contracts and module boundaries |
| `v0.10.0` | Identity and multi-tenancy | Organisations, memberships, roles and tenant isolation |
| `v0.11.0` | Cryptography and key management | Reviewed encryption, recovery, rotation and revocation design |
| `v0.12.0` | Secure evidence storage | Controlled uploads, integrity checks and secure downloads |

</details>

<details>
<summary><strong>Stage II — Secure Deal Room · v0.13 to v1.0</strong></summary>

| Version | Focus | Intended outcome |
|---|---|---|
| `v0.13.0` | Deal Room workflows | Rooms, clients, checklists and restricted invitations |
| `v0.14.0` | Audit and retention | Activity history, expiry, revocation and lifecycle policies |
| `v0.15.0` | Web applications | Firm console and client upload portal |
| `v0.16.0` | Security and QA | Integration, E2E, security, recovery and load testing |
| `v1.0.0` | Initial commercial release | Pilot-ready Secure Deal Room for selected firms |

</details>

<details>
<summary><strong>Stage III — Evidence intelligence · v1.1 to v1.4</strong></summary>

| Version | Focus | Intended outcome |
|---|---|---|
| `v1.1.0` | Evidence management | Collections, annotations, provenance and richer metadata |
| `v1.2.0` | Media processing | Image, video and audio processing pipelines |
| `v1.3.0` | Multimodal intelligence | OCR, classification, object detection and speech/video analysis |
| `v1.4.0` | Search and investigation | Full-text, metadata, visual and semantic search; timelines |

</details>

<details>
<summary><strong>Stage IV and V — Enterprise and platform expansion · v1.5 to v2.0</strong></summary>

| Version | Focus | Intended outcome |
|---|---|---|
| `v1.5.0` | Workflow automation | Assignments, reviews, approvals, notifications and integrations |
| `v1.6.0` | Scale and resilience | Capacity planning, recovery, observability and cost optimisation |
| `v2.0.0` | Platform expansion | Customer APIs, SDKs, usage metering, billing and additional industry workflows |

</details>

---

## 09 · Existing engineering foundation

VIEP evolves from the Enterprise Media Storage Service. The following capabilities are documented for the existing `v0.7.0` foundation; they should not be mistaken for completed VIEP product functionality.

<details>
<summary><strong>View documented v0.7.0 storage capabilities</strong></summary>

- Spring Boot 3 and Java 21 application foundation.
- Maven-based build.
- MongoDB-backed file metadata.
- MinIO integration and AWS S3 SDK v2 integration.
- Bucket create, delete, list and existence operations.
- Object upload, download, delete, list, copy, move and rename operations.
- Streaming upload support.
- UUID-based stored object names.
- SHA-256 checksum and ETag metadata.
- File type classification and upload timestamps.
- Metadata search, pagination, sorting and MongoDB indexes.
- Archive, restore, soft-delete and permanent-delete lifecycle operations.
- Storage overview and bucket, user, file-type and metadata statistics.
- Largest-file, recent-upload, file-distribution, bucket and monthly-growth analytics.
- Swagger/OpenAPI documentation.
- Request validation and global exception handling.

</details>

| Area | Existing documented foundation | Still required |
|---|---|---|
| Storage | Object and bucket operations | Tenant-aware evidence policies and client workflows |
| Metadata | File metadata and search | Organisations, rooms, clients and checklists |
| Security | Validation and exception handling | Full identity, multi-tenancy, fine-grained authorisation and key management |
| Audit | Metadata and lifecycle information | Purpose-designed activity history |
| Experience | Storage APIs and API documentation | Firm console and client portal |
| Retention | Archive, restore and deletion operations | Policy-driven retention and verifiable deletion |
| Intelligence | Storage analytics | Document, image, audio and video analysis pipelines |

---

## 10 · Proposed backend module structure

This is a target logical structure, not a claim that every module already exists.

```text
com.viep
├── identity
├── organisation
├── membership
├── workspace
├── dealroom
├── clientportal
├── evidence
├── upload
├── storage
├── encryption
├── keymanagement
├── audit
├── retention
├── destruction
├── notification
├── security
├── processing
├── intelligence
├── search
├── investigation
├── workflow
├── analytics
├── integration
└── common
```

---

## 11 · What success looks like

The first commercial milestone is not a large object count or an advanced AI demo. It is a small group of firms repeatedly using—and being willing to pay for—the core workflow.

| Pilot metric | What it measures |
|---|---|
| Time from request to complete submission | Whether collection delays are reduced. |
| Follow-ups per matter | Whether manual chasing is reduced. |
| Complete submission rate | Whether evidence requests are clear. |
| Staff time spent organising evidence | Whether administrative effort falls. |
| Active rooms per firm | Whether the workflow is adopted. |
| Client upload completion rate | Whether the portal is usable. |
| Failed uploads and support incidents | Whether the product is reliable. |
| Repeat usage and renewal | Whether the product delivers continuing value. |

---

## 12 · Engineering principles

- Preserve original evidence and separate it from derived artefacts.
- Enforce tenant isolation at both application and data-access layers.
- Authorise every sensitive object operation; do not rely only on UI visibility.
- Use short-lived, scoped access mechanisms for external uploads and downloads.
- Keep secrets out of source control and rotate exposed credentials.
- Treat object storage and database updates as separate failure domains; design reconciliation.
- Use durable asynchronous processing for work that must survive application restarts.
- Version processing logic and record model/tool versions for derived outputs.
- Test denied access and cross-tenant isolation, not only successful requests.
- Prefer a modular monolith until operational evidence justifies service extraction.
- Measure performance and cost before introducing complex infrastructure.

---

## 13 · Project status

VIEP is evolving from a media-storage engineering foundation toward a secure evidence workflow product and, later, a broader visual intelligence platform.

- **Existing foundation:** documented storage, metadata and analytics capabilities at `v0.7.0`.
- **Next engineering focus:** stabilise the repository, improve tests and reliability, and define the new business domain.
- **First product target:** Secure Deal Room.
- **Long-term direction:** evidence intelligence across documents, images, audio and video.

No claim is made that the complete product, security modes or future intelligence pipeline is already implemented.

---

<div align="center">

## ◈ VIEP

### Collect with confidence. Understand with context.

**Visual Intelligence & Evidence Platform**

<sub>Product vision and engineering roadmap · Subject to customer validation</sub>

</div>
