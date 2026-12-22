<div align="center">

# ◈ VIEP
### Visual Intelligence & Evidence Platform

**Collect. Protect. Understand. Act.**

A secure evidence workspace evolving into an intelligence platform for organisations that work with sensitive documents and digital media.

<br/>

![Status](https://img.shields.io/badge/status-early%20development-8B5CF6?style=for-the-badge)
![Product](https://img.shields.io/badge/first%20product-Secure%20Deal%20Room-0EA5E9?style=for-the-badge)
![Roadmap](https://img.shields.io/badge/roadmap-evolving-14B8A6?style=for-the-badge)

<br/>

**The vision:** make evidence easier to collect, safer to manage, and more useful to understand.

</div>

---

## ✦ At a glance

| | |
|---|---|
| **Project** | Visual Intelligence & Evidence Platform (VIEP) |
| **First product** | Secure Deal Room |
| **Initial audience** | CA firms, law firms, financial and business advisory firms |
| **Core problem** | Sensitive client evidence is scattered across email, messaging apps, shared drives and spreadsheets |
| **Product direction** | Secure collection → evidence management → authorised intelligence → workflows |
| **Current foundation** | Enterprise Media Storage Service, documented through v0.7.0 |
| **Project status** | Product and architecture in planned development |

> [!IMPORTANT]
> VIEP is the planned product direction. The existing repository provides a media-storage foundation; it does **not** mean that the complete Secure Deal Room or AI intelligence platform is already implemented. This README distinguishes existing capabilities from planned work.

---

## ◈ The problem we're solving

Organisations routinely ask clients, customers, vendors and external teams to provide important documents and media. Yet the process often looks like this:

```text
Email attachments ─────┐
WhatsApp messages ─────┤
Shared-drive links ────┼──► Manual sorting ──► Spreadsheet tracking
Scanned documents ─────┤                         │
Follow-up messages ────┘                         ▼
                                           Unclear status,
                                           duplicated effort,
                                           fragmented access
```

This creates more than a storage problem.

- **Fragmented collection** — files arrive through channels that are difficult to consolidate.
- **Unclear requirements** — clients may not know exactly what is still missing.
- **Manual follow-ups** — employees repeatedly chase documents and update spreadsheets.
- **Weak context** — files become detached from the client, matter or request they belong to.
- **Limited traceability** — it can be difficult to understand who uploaded, accessed or changed an item.
- **Operational friction** — the process becomes harder to manage as client and matter volume grows.

### The VIEP approach

Bring the request, submission, evidence, permissions and review activity into one structured workflow.

---

## 🚀 First product: Secure Deal Room

**Secure Deal Room** is the first product planned for VIEP.

It gives a professional firm a dedicated workspace to request confidential information from a client, track submissions and review the evidence in context.

<div align="center">

| Without a structured workflow | With Secure Deal Room |
|:---:|:---:|
| Files spread across email and chat | One room for each client or matter |
| Manual document checklists | A clear evidence checklist |
| Repeated status follow-ups | Visible submission progress |
| Generic shared links | Restricted, revocable access |
| Disconnected file history | Recorded activity and evidence context |

</div>

### Who it's designed for

| Customer segment | Example workflow |
|---|---|
| **Chartered Accountancy firms** | Collect financial statements, invoices, tax records and supporting documents. |
| **Law firms** | Collect contracts, correspondence, identity documents and matter-related evidence. |
| **Financial & business advisory** | Gather information for due diligence, valuations and transactions. |
| **Other professional services** | Standardise recurring collection of sensitive client information. |

These are target segments to validate—not claims of existing customers or confirmed market demand.

### How it works

```mermaid
flowchart TD
    A["Firm creates a workspace"] --> B["Create a client / matter room"]
    B --> C["Add evidence checklist"]
    C --> D["Send restricted invitation"]
    D --> E["Client uploads requested files"]
    E --> F["Track received and missing items"]
    F --> G["Authorised review"]
    G --> H["Close, retain or delete under policy"]

    classDef primary fill:#312e81,stroke:#818cf8,color:#fff
    classDef outcome fill:#064e3b,stroke:#34d399,color:#fff
    class A,B,C,D,E,F,G primary
    class H outcome
```

### Core capabilities planned for the first release

| Capability | Why it matters |
|---|---|
| Organisation workspaces | Separate each firm's data and administration. |
| Team membership and roles | Give employees access appropriate to their responsibilities. |
| Deal Rooms | Keep evidence grouped by client, transaction or matter. |
| Evidence checklists | Make document requests clear and measurable. |
| Restricted client links | Reduce onboarding friction for external contributors. |
| Secure uploads and downloads | Protect evidence in transit and at rest. |
| Submission tracking | Show which requirements are complete or outstanding. |
| Activity history | Make important actions reviewable. |
| Expiry and revocation | End access when it is no longer needed. |
| Retention workflows | Apply a defined lifecycle to evidence. |

---

## 🧭 Product vision

VIEP is intended to grow beyond secure file collection into an evidence lifecycle platform.

<div align="center">

```mermaid
flowchart LR
    A["01 · COLLECT"] --> B["02 · PROTECT"]
    B --> C["03 · ORGANISE"]
    C --> D["04 · UNDERSTAND"]
    D --> E["05 · ACT"]

    A1["Client uploads<br/>External sources"] -.-> A
    B1["Permissions<br/>Encryption"] -.-> B
    C1["Cases · Matters<br/>Evidence records"] -.-> C
    D1["OCR · Search<br/>Media intelligence"] -.-> D
    E1["Reviews<br/>Approvals · Reports"] -.-> E
```

</div>

| Platform layer | What it will enable |
|---|---|
| **Secure ingestion** | Collect files from clients and authorised external contributors. |
| **Evidence management** | Organise files by organisation, client, matter, case or project. |
| **Integrity & audit** | Preserve checksums, timestamps and relevant activity records. |
| **Media processing** | Generate previews, extract metadata, transcode media and extract video frames. |
| **Document intelligence** | OCR, text extraction and document classification. |
| **Visual intelligence** | Image classification, object detection and visual search. |
| **Audio & video intelligence** | Transcription and timestamped media analysis. |
| **Evidence search** | Search metadata, extracted text and authorised semantic representations. |
| **Investigation workspace** | Build collections, annotations and timelines. |
| **Workflow automation** | Assign reviews, request approvals and trigger notifications. |

> **Build sequence matters:** secure collection and evidence management come first. Advanced AI and investigation features follow only when the foundation is reliable and customer demand is demonstrated.

---

## 🔐 Security is a product foundation

VIEP is intended to handle sensitive information. Its security design must be explicit about what the platform can and cannot access.

### Two distinct evidence modes

<table>
<tr>
<td width="50%" valign="top">

### 🔒 Confidential Evidence Mode

For customers who prioritise confidentiality.

- Encrypt files in the client application before upload.
- Store ciphertext and limited non-secret metadata.
- Keep decryption keys under authorised customer control.
- Do not inspect confidential-mode plaintext for routine server-side analysis.

**Trade-off:** ordinary server-side OCR, malware scanning and AI analysis cannot operate on ciphertext.

</td>
<td width="50%" valign="top">

### 🧠 Intelligence-enabled Evidence Mode

For customers who explicitly authorise processing.

- Use isolated workers for approved processing.
- Preserve originals separately from derived outputs.
- Record processing activity and model/tool versions.
- Apply tenant permissions and retention rules to outputs.

**Trade-off:** this mode does not provide the same zero-knowledge guarantee. Approved processing workers can access plaintext.

</td>
</tr>
</table>

### Evidence trust model

| Layer | What it represents |
|---|---|
| **Original evidence** | The submitted source file and available source information. |
| **Integrity information** | Checksums, timestamps and recorded custody-related events. |
| **Derived evidence** | Previews, extracted text, converted media, frames and machine-generated outputs. |
| **Verified observations** | Findings reviewed and confirmed by an authorised human. |

A checksum can help detect changes to bytes relative to a known value. It does **not** independently prove who created a file, whether its contents are truthful, or whether an entire chain of custody is authentic.

### Security work that must be engineered and tested

- Tenant isolation and object-level authorisation.
- Invitation-link expiry, scope and revocation.
- Encryption, key wrapping, recovery and rotation.
- Employee offboarding and compromised-device response.
- Malware handling appropriate to the selected evidence mode.
- Audit-log integrity and independent verification.
- Backup, replica and deletion lifecycle.
- Metadata leakage and access-pattern exposure.
- Browser application integrity and protection against compromised client code.

> [!WARNING]
> No compliance certification, legal admissibility guarantee or production security certification is claimed here. Those require defined scope, implementation evidence and independent assessment.

---

## 🏗️ Technology direction

The architecture is intended to support a dependable first product without introducing distributed-system complexity prematurely.

| Layer | Proposed technology | Responsibility |
|---|---|---|
| Web application | React · TypeScript · Tailwind CSS | Firm console and client portal |
| Core backend | Java 21 · Spring Boot | Business workflows, identity, permissions and APIs |
| Primary business database | PostgreSQL | Organisations, memberships, rooms, checklists and workflow state |
| Object storage | Amazon S3 · MinIO for local development | Original evidence and derived files |
| Cache / rate limiting | Redis, where justified | Short-lived state and performance support |
| Async processing | Managed queue or message broker | Durable background work |
| Media processing | FFmpeg · isolated workers | Preview generation, transcoding and frame extraction |
| Intelligence services | Python · selected managed services | OCR, classification and multimodal analysis |
| Observability | OpenTelemetry · Prometheus · Grafana | Metrics, traces and operational visibility |
| Testing | JUnit 5 · Mockito · Testcontainers · Playwright · k6 | Unit, integration, E2E and load testing |
| Delivery | Docker · GitHub Actions · Terraform | Repeatable builds and infrastructure |

<details>
<summary><strong>Why PostgreSQL for the new business domain?</strong></summary>

The existing storage foundation uses MongoDB for file metadata. The proposed VIEP business domain includes organisations, memberships, rooms, permissions, checklists and workflow state—entities with strong relational constraints.

PostgreSQL is therefore the proposed primary database for the new domain. Whether existing MongoDB metadata is migrated or temporarily coexists with PostgreSQL should be decided during architecture work, not assumed in advance.

</details>

<details>
<summary><strong>Why a modular monolith first?</strong></summary>

A modular monolith provides clear domain boundaries while keeping deployment, transactions, debugging and local development manageable. Background workers can be separated when workload or reliability requirements justify it. Microservices are not a first-release requirement.

</details>

---

## 🗺️ Roadmap

The roadmap is a proposed sequence, not a statement that these releases are complete. Priorities and version labels may change as technical findings and customer feedback emerge.

<details open>
<summary><strong>Stage I — Stabilise the foundation · v0.8–v0.12</strong></summary>

| Version | Focus | Intended outcome |
|---|---|---|
| `v0.7.0` | Existing storage foundation | Documented storage, metadata and analytics capabilities |
| `v0.8.0` | Repository stabilisation | Security cleanup, reliability fixes, meaningful tests and CI |
| `v0.9.0` | Domain and architecture | Business model, database design, API contracts and module boundaries |
| `v0.10.0` | Identity and multi-tenancy | Organisations, memberships, roles and tenant isolation |
| `v0.11.0` | Cryptography and key management | Reviewed encryption, recovery, rotation and revocation design |
| `v0.12.0` | Secure evidence storage | Controlled uploads, integrity checks and secure downloads |

</details>

<details>
<summary><strong>Stage II — Secure Deal Room · v0.13–v1.0</strong></summary>

| Version | Focus | Intended outcome |
|---|---|---|
| `v0.13.0` | Deal Room workflows | Rooms, clients, checklists and restricted invitations |
| `v0.14.0` | Audit and retention | Activity history, expiry, revocation and lifecycle policies |
| `v0.15.0` | Web applications | Firm console and client upload portal |
| `v0.16.0` | Security and QA | Integration, E2E, security, recovery and load testing |
| `v1.0.0` | Initial commercial release | Pilot-ready Secure Deal Room for selected firms |

</details>

<details>
<summary><strong>Stage III — Evidence intelligence · v1.1–v1.4</strong></summary>

| Version | Focus | Intended outcome |
|---|---|---|
| `v1.1.0` | Evidence management | Collections, annotations, provenance and richer metadata |
| `v1.2.0` | Media processing | Image, video and audio processing pipelines |
| `v1.3.0` | Multimodal intelligence | OCR, classification, object detection and speech/video analysis |
| `v1.4.0` | Search and investigation | Full-text, metadata, visual and semantic search; timelines |

</details>

<details>
<summary><strong>Stage IV & V — Enterprise and platform expansion · v1.5–v2.0</strong></summary>

| Version | Focus | Intended outcome |
|---|---|---|
| `v1.5.0` | Workflow automation | Assignments, reviews, approvals, notifications and integrations |
| `v1.6.0` | Scale and resilience | Capacity planning, recovery, observability and cost optimisation |
| `v2.0.0` | Platform expansion | Customer APIs, SDKs, usage metering, billing and additional industry workflows |

</details>

---

## 📦 Existing engineering foundation

VIEP evolves from the **Enterprise Media Storage Service**. The following list describes the capabilities documented for the existing `v0.7.0` foundation.

<details>
<summary><strong>View documented v0.7.0 capabilities</strong></summary>

- Spring Boot 3 and Java 21 application foundation.
- Maven-based build.
- MongoDB-backed file metadata.
- MinIO integration.
- AWS S3 SDK v2 integration.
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

### Foundation versus planned product

| Area | Existing documented foundation | Still required |
|---|---|---|
| Storage | Object and bucket operations | Tenant-aware evidence policies and client workflows |
| Metadata | File metadata and search | Organisations, rooms, clients and checklists |
| Security | Validation and exception handling | Full identity, multi-tenancy, fine-grained authorisation and key management |
| Audit | Metadata and lifecycle information | Purpose-designed, tamper-evident activity history |
| User experience | Storage APIs and API documentation | Firm console and client portal |
| Retention | Archive, restore and deletion operations | Policy-driven retention and verifiable deletion processes |
| Intelligence | Storage analytics | Document, image, audio and video analysis pipelines |

---

## 📈 Validate the business, not just the technology

The product direction is a hypothesis until it is tested with real firms and real workflows.

### Questions to validate

- How do firms currently request and receive client documents?
- Which parts of the process consume the most staff time?
- How often are submissions incomplete or delayed?
- What security, privacy and retention requirements are mandatory?
- Who owns the purchasing decision and budget?
- Which existing tools would customers replace—or continue using?
- What would make a firm trust a new platform with sensitive evidence?

### Pilot metrics

| Metric | What it tells us |
|---|---|
| Time from request to complete submission | Whether collection delays are reduced |
| Follow-ups per matter | Whether manual chasing is reduced |
| Complete submission rate | Whether requests are clearer |
| Staff time spent organising evidence | Whether administrative effort falls |
| Active rooms per firm | Whether the workflow is adopted |
| Client upload completion rate | Whether the portal is usable |
| Failed uploads and support incidents | Whether the product is reliable |
| Repeat usage and renewal | Whether the product delivers ongoing value |

**The first milestone is not a massive object count or a complex AI demo. It is a small group of firms repeatedly using—and being willing to pay for—the core workflow.**

---

## 🧱 Proposed backend domain structure

This is the intended logical structure as the application evolves. It is not a claim that every module currently exists.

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

## 🎯 First-release focus

<details open>
<summary><strong>In scope for Secure Deal Room v1.0</strong></summary>

- [ ] Organisation and team workspaces
- [ ] Membership and role management
- [ ] Deal Rooms linked to a client or matter
- [ ] Configurable evidence checklists
- [ ] Restricted client invitations
- [ ] Secure file upload and download
- [ ] Upload status and evidence metadata
- [ ] Access expiry and revocation
- [ ] Activity history
- [ ] Retention and deletion workflows
- [ ] Firm-facing and client-facing web experiences
- [ ] Tested tenant and object-level authorisation

</details>

<details>
<summary><strong>Not required for the first release</strong></summary>

- General-purpose AI investigation suite
- Real-time video analytics
- Large-scale GPU infrastructure
- Every possible third-party integration
- Microservices for every domain
- Multi-cloud deployment
- Claims of guaranteed authenticity or legal admissibility
- Unverified compliance or security certifications

</details>

---

## ⚙️ Engineering principles

1. **Preserve originals.** Keep source evidence separate from previews, conversions and AI-generated outputs.
2. **Enforce tenant boundaries.** Check authorisation at both application and data-access layers.
3. **Treat storage and metadata as separate failure domains.** Design reconciliation for partial failures.
4. **Use scoped access.** Prefer short-lived, limited upload and download permissions.
5. **Keep secrets out of source control.** Externalise credentials and rotate anything that may have been exposed.
6. **Make processing traceable.** Record processing status and relevant model/tool versions.
7. **Test security boundaries.** Test denied access and cross-tenant isolation, not only successful requests.
8. **Scale from evidence.** Measure workload, reliability and cost before adding infrastructure complexity.

---

## 🤝 Contributing

The project is evolving from a media-storage foundation toward a secure evidence workflow product.

Contributions should prioritise:

- Correctness and security.
- Clear domain boundaries.
- Meaningful automated tests.
- Recoverable failure handling.
- Maintainable implementation.
- Demonstrable customer value.

Before proposing a large architectural change, explain the business or operational problem it solves.

---

## ✦ Long-term ambition

VIEP starts by helping professional firms **collect <div align="center">

# ◈ VIEP
### Visual Intelligence & Evidence Platform

**Collect. Protect. Understand. Act.**

A secure evidence workspace evolving into an intelligence platform for organisations that work with sensitive documents and digital media.

<br/>

![Status](https://img.shields.io/badge/status-early%20development-8B5CF6?style=for-the-badge)
![Product](https://img.shields.io/badge/first%20product-Secure%20Deal%20Room-0EA5E9?style=for-the-badge)
![Roadmap](https://img.shields.io/badge/roadmap-evolving-14B8A6?style=for-the-badge)

<br/>

**The vision:** make evidence easier to collect, safer to manage, and more useful to understand.

</div>

---

## ✦ At a glance

| | |
|---|---|
| **Project** | Visual Intelligence & Evidence Platform (VIEP) |
| **First product** | Secure Deal Room |
| **Initial audience** | CA firms, law firms, financial and business advisory firms |
| **Core problem** | Sensitive client evidence is scattered across email, messaging apps, shared drives and spreadsheets |
| **Product direction** | Secure collection → evidence management → authorised intelligence → workflows |
| **Current foundation** | Enterprise Media Storage Service, documented through v0.7.0 |
| **Project status** | Product and architecture in planned development |

> [!IMPORTANT]
> VIEP is the planned product direction. The existing repository provides a media-storage foundation; it does **not** mean that the complete Secure Deal Room or AI intelligence platform is already implemented. This README distinguishes existing capabilities from planned work.

---

## ◈ The problem we're solving

Organisations routinely ask clients, customers, vendors and external teams to provide important documents and media. Yet the process often looks like this:

```text
Email attachments ─────┐
WhatsApp messages ─────┤
Shared-drive links ────┼──► Manual sorting ──► Spreadsheet tracking
Scanned documents ─────┤                         │
Follow-up messages ────┘                         ▼
                                           Unclear status,
                                           duplicated effort,
                                           fragmented access
```

This creates more than a storage problem.

- **Fragmented collection** — files arrive through channels that are difficult to consolidate.
- **Unclear requirements** — clients may not know exactly what is still missing.
- **Manual follow-ups** — employees repeatedly chase documents and update spreadsheets.
- **Weak context** — files become detached from the client, matter or request they belong to.
- **Limited traceability** — it can be difficult to understand who uploaded, accessed or changed an item.
- **Operational friction** — the process becomes harder to manage as client and matter volume grows.

### The VIEP approach

Bring the request, submission, evidence, permissions and review activity into one structured workflow.

---

## 🚀 First product: Secure Deal Room

**Secure Deal Room** is the first product planned for VIEP.

It gives a professional firm a dedicated workspace to request confidential information from a client, track submissions and review the evidence in context.

<div align="center">

| Without a structured workflow | With Secure Deal Room |
|:---:|:---:|
| Files spread across email and chat | One room for each client or matter |
| Manual document checklists | A clear evidence checklist |
| Repeated status follow-ups | Visible submission progress |
| Generic shared links | Restricted, revocable access |
| Disconnected file history | Recorded activity and evidence context |

</div>

### Who it's designed for

| Customer segment | Example workflow |
|---|---|
| **Chartered Accountancy firms** | Collect financial statements, invoices, tax records and supporting documents. |
| **Law firms** | Collect contracts, correspondence, identity documents and matter-related evidence. |
| **Financial & business advisory** | Gather information for due diligence, valuations and transactions. |
| **Other professional services** | Standardise recurring collection of sensitive client information. |

These are target segments to validate—not claims of existing customers or confirmed market demand.

### How it works

```mermaid
flowchart TD
    A[Firm creates workspace] --> B[Create client matter room]
    B --> C[Add evidence checklist]
    C --> D[Send client invitation]
    D --> E[Client uploads files]
    E --> F[Track submitted and missing items]
    F --> G[Authorised team review]
    G --> H[Close room and apply retention policy]
```

### Core capabilities planned for the first release

| Capability | Why it matters |
|---|---|
| Organisation workspaces | Separate each firm's data and administration. |
| Team membership and roles | Give employees access appropriate to their responsibilities. |
| Deal Rooms | Keep evidence grouped by client, transaction or matter. |
| Evidence checklists | Make document requests clear and measurable. |
| Restricted client links | Reduce onboarding friction for external contributors. |
| Secure uploads and downloads | Protect evidence in transit and at rest. |
| Submission tracking | Show which requirements are complete or outstanding. |
| Activity history | Make important actions reviewable. |
| Expiry and revocation | End access when it is no longer needed. |
| Retention workflows | Apply a defined lifecycle to evidence. |

---

## 🧭 Product vision

VIEP is intended to grow beyond secure file collection into an evidence lifecycle platform.



```mermaid
flowchart LR
    A[Collect] --> B[Protect]
    B --> C[Organise]
    C --> D[Understand]
    D --> E[Act]
```



| Platform layer | What it will enable |
|---|---|
| **Secure ingestion** | Collect files from clients and authorised external contributors. |
| **Evidence management** | Organise files by organisation, client, matter, case or project. |
| **Integrity & audit** | Preserve checksums, timestamps and relevant activity records. |
| **Media processing** | Generate previews, extract metadata, transcode media and extract video frames. |
| **Document intelligence** | OCR, text extraction and document classification. |
| **Visual intelligence** | Image classification, object detection and visual search. |
| **Audio & video intelligence** | Transcription and timestamped media analysis. |
| **Evidence search** | Search metadata, extracted text and authorised semantic representations. |
| **Investigation workspace** | Build collections, annotations and timelines. |
| **Workflow automation** | Assign reviews, request approvals and trigger notifications. |

> **Build sequence matters:** secure collection and evidence management come first. Advanced AI and investigation features follow only when the foundation is reliable and customer demand is demonstrated.

---

## 🔐 Security is a product foundation

VIEP is intended to handle sensitive information. Its security design must be explicit about what the platform can and cannot access.

### Two distinct evidence modes

<table>
<tr>
<td width="50%" valign="top">

### 🔒 Confidential Evidence Mode

For customers who prioritise confidentiality.

- Encrypt files in the client application before upload.
- Store ciphertext and limited non-secret metadata.
- Keep decryption keys under authorised customer control.
- Do not inspect confidential-mode plaintext for routine server-side analysis.

**Trade-off:** ordinary server-side OCR, malware scanning and AI analysis cannot operate on ciphertext.

</td>
<td width="50%" valign="top">

### 🧠 Intelligence-enabled Evidence Mode

For customers who explicitly authorise processing.

- Use isolated workers for approved processing.
- Preserve originals separately from derived outputs.
- Record processing activity and model/tool versions.
- Apply tenant permissions and retention rules to outputs.

**Trade-off:** this mode does not provide the same zero-knowledge guarantee. Approved processing workers can access plaintext.

</td>
</tr>
</table>

### Evidence trust model

| Layer | What it represents |
|---|---|
| **Original evidence** | The submitted source file and available source information. |
| **Integrity information** | Checksums, timestamps and recorded custody-related events. |
| **Derived evidence** | Previews, extracted text, converted media, frames and machine-generated outputs. |
| **Verified observations** | Findings reviewed and confirmed by an authorised human. |

A checksum can help detect changes to bytes relative to a known value. It does **not** independently prove who created a file, whether its contents are truthful, or whether an entire chain of custody is authentic.

### Security work that must be engineered and tested

- Tenant isolation and object-level authorisation.
- Invitation-link expiry, scope and revocation.
- Encryption, key wrapping, recovery and rotation.
- Employee offboarding and compromised-device response.
- Malware handling appropriate to the selected evidence mode.
- Audit-log integrity and independent verification.
- Backup, replica and deletion lifecycle.
- Metadata leakage and access-pattern exposure.
- Browser application integrity and protection against compromised client code.

> [!WARNING]
> No compliance certification, legal admissibility guarantee or production security certification is claimed here. Those require defined scope, implementation evidence and independent assessment.

---

## 🏗️ Technology direction

The architecture is intended to support a dependable first product without introducing distributed-system complexity prematurely.

| Layer | Proposed technology | Responsibility |
|---|---|---|
| Web application | React · TypeScript · Tailwind CSS | Firm console and client portal |
| Core backend | Java 21 · Spring Boot | Business workflows, identity, permissions and APIs |
| Primary business database | PostgreSQL | Organisations, memberships, rooms, checklists and workflow state |
| Object storage | Amazon S3 · MinIO for local development | Original evidence and derived files |
| Cache / rate limiting | Redis, where justified | Short-lived state and performance support |
| Async processing | Managed queue or message broker | Durable background work |
| Media processing | FFmpeg · isolated workers | Preview generation, transcoding and frame extraction |
| Intelligence services | Python · selected managed services | OCR, classification and multimodal analysis |
| Observability | OpenTelemetry · Prometheus · Grafana | Metrics, traces and operational visibility |
| Testing | JUnit 5 · Mockito · Testcontainers · Playwright · k6 | Unit, integration, E2E and load testing |
| Delivery | Docker · GitHub Actions · Terraform | Repeatable builds and infrastructure |

<details>
<summary><strong>Why PostgreSQL for the new business domain?</strong></summary>

The existing storage foundation uses MongoDB for file metadata. The proposed VIEP business domain includes organisations, memberships, rooms, permissions, checklists and workflow state—entities with strong relational constraints.

PostgreSQL is therefore the proposed primary database for the new domain. Whether existing MongoDB metadata is migrated or temporarily coexists with PostgreSQL should be decided during architecture work, not assumed in advance.

</details>

<details>
<summary><strong>Why a modular monolith first?</strong></summary>

A modular monolith provides clear domain boundaries while keeping deployment, transactions, debugging and local development manageable. Background workers can be separated when workload or reliability requirements justify it. Microservices are not a first-release requirement.

</details>

---

## 🗺️ Roadmap

The roadmap is a proposed sequence, not a statement that these releases are complete. Priorities and version labels may change as technical findings and customer feedback emerge.

<details open>
<summary><strong>Stage I — Stabilise the foundation · v0.8–v0.12</strong></summary>

| Version | Focus | Intended outcome |
|---|---|---|
| `v0.7.0` | Existing storage foundation | Documented storage, metadata and analytics capabilities |
| `v0.8.0` | Repository stabilisation | Security cleanup, reliability fixes, meaningful tests and CI |
| `v0.9.0` | Domain and architecture | Business model, database design, API contracts and module boundaries |
| `v0.10.0` | Identity and multi-tenancy | Organisations, memberships, roles and tenant isolation |
| `v0.11.0` | Cryptography and key management | Reviewed encryption, recovery, rotation and revocation design |
| `v0.12.0` | Secure evidence storage | Controlled uploads, integrity checks and secure downloads |

</details>

<details>
<summary><strong>Stage II — Secure Deal Room · v0.13–v1.0</strong></summary>

| Version | Focus | Intended outcome |
|---|---|---|
| `v0.13.0` | Deal Room workflows | Rooms, clients, checklists and restricted invitations |
| `v0.14.0` | Audit and retention | Activity history, expiry, revocation and lifecycle policies |
| `v0.15.0` | Web applications | Firm console and client upload portal |
| `v0.16.0` | Security and QA | Integration, E2E, security, recovery and load testing |
| `v1.0.0` | Initial commercial release | Pilot-ready Secure Deal Room for selected firms |

</details>

<details>
<summary><strong>Stage III — Evidence intelligence · v1.1–v1.4</strong></summary>

| Version | Focus | Intended outcome |
|---|---|---|
| `v1.1.0` | Evidence management | Collections, annotations, provenance and richer metadata |
| `v1.2.0` | Media processing | Image, video and audio processing pipelines |
| `v1.3.0` | Multimodal intelligence | OCR, classification, object detection and speech/video analysis |
| `v1.4.0` | Search and investigation | Full-text, metadata, visual and semantic search; timelines |

</details>

<details>
<summary><strong>Stage IV & V — Enterprise and platform expansion · v1.5–v2.0</strong></summary>

| Version | Focus | Intended outcome |
|---|---|---|
| `v1.5.0` | Workflow automation | Assignments, reviews, approvals, notifications and integrations |
| `v1.6.0` | Scale and resilience | Capacity planning, recovery, observability and cost optimisation |
| `v2.0.0` | Platform expansion | Customer APIs, SDKs, usage metering, billing and additional industry workflows |

</details>

---

## 📦 Existing engineering foundation

VIEP evolves from the **Enterprise Media Storage Service**. The following list describes the capabilities documented for the existing `v0.7.0` foundation.

<details>
<summary><strong>View documented v0.7.0 capabilities</strong></summary>

- Spring Boot 3 and Java 21 application foundation.
- Maven-based build.
- MongoDB-backed file metadata.
- MinIO integration.
- AWS S3 SDK v2 integration.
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

### Foundation versus planned product

| Area | Existing documented foundation | Still required |
|---|---|---|
| Storage | Object and bucket operations | Tenant-aware evidence policies and client workflows |
| Metadata | File metadata and search | Organisations, rooms, clients and checklists |
| Security | Validation and exception handling | Full identity, multi-tenancy, fine-grained authorisation and key management |
| Audit | Metadata and lifecycle information | Purpose-designed, tamper-evident activity history |
| User experience | Storage APIs and API documentation | Firm console and client portal |
| Retention | Archive, restore and deletion operations | Policy-driven retention and verifiable deletion processes |
| Intelligence | Storage analytics | Document, image, audio and video analysis pipelines |

---

## 📈 Validate the business, not just the technology

The product direction is a hypothesis until it is tested with real firms and real workflows.

### Questions to validate

- How do firms currently request and receive client documents?
- Which parts of the process consume the most staff time?
- How often are submissions incomplete or delayed?
- What security, privacy and retention requirements are mandatory?
- Who owns the purchasing decision and budget?
- Which existing tools would customers replace—or continue using?
- What would make a firm trust a new platform with sensitive evidence?

### Pilot metrics

| Metric | What it tells us |
|---|---|
| Time from request to complete submission | Whether collection delays are reduced |
| Follow-ups per matter | Whether manual chasing is reduced |
| Complete submission rate | Whether requests are clearer |
| Staff time spent organising evidence | Whether administrative effort falls |
| Active rooms per firm | Whether the workflow is adopted |
| Client upload completion rate | Whether the portal is usable |
| Failed uploads and support incidents | Whether the product is reliable |
| Repeat usage and renewal | Whether the product delivers ongoing value |

**The first milestone is not a massive object count or a complex AI demo. It is a small group of firms repeatedly using—and being willing to pay for—the core workflow.**

---

## 🧱 Proposed backend domain structure

This is the intended logical structure as the application evolves. It is not a claim that every module currently exists.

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

## 🎯 First-release focus

<details open>
<summary><strong>In scope for Secure Deal Room v1.0</strong></summary>

- [ ] Organisation and team workspaces
- [ ] Membership and role management
- [ ] Deal Rooms linked to a client or matter
- [ ] Configurable evidence checklists
- [ ] Restricted client invitations
- [ ] Secure file upload and download
- [ ] Upload status and evidence metadata
- [ ] Access expiry and revocation
- [ ] Activity history
- [ ] Retention and deletion workflows
- [ ] Firm-facing and client-facing web experiences
- [ ] Tested tenant and object-level authorisation

</details>

<details>
<summary><strong>Not required for the first release</strong></summary>

- General-purpose AI investigation suite
- Real-time video analytics
- Large-scale GPU infrastructure
- Every possible third-party integration
- Microservices for every domain
- Multi-cloud deployment
- Claims of guaranteed authenticity or legal admissibility
- Unverified compliance or security certifications

</details>

---

## ⚙️ Engineering principles

1. **Preserve originals.** Keep source evidence separate from previews, conversions and AI-generated outputs.
2. **Enforce tenant boundaries.** Check authorisation at both application and data-access layers.
3. **Treat storage and metadata as separate failure domains.** Design reconciliation for partial failures.
4. **Use scoped access.** Prefer short-lived, limited upload and download permissions.
5. **Keep secrets out of source control.** Externalise credentials and rotate anything that may have been exposed.
6. **Make processing traceable.** Record processing status and relevant model/tool versions.
7. **Test security boundaries.** Test denied access and cross-tenant isolation, not only successful requests.
8. **Scale from evidence.** Measure workload, reliability and cost before adding infrastructure complexity.

---

## 🤝 Contributing

The project is evolving from a media-storage foundation toward a secure evidence workflow product.

Contributions should prioritise:

- Correctness and security.
- Clear domain boundaries.
- Meaningful automated tests.
- Recoverable failure handling.
- Maintainable implementation.
- Demonstrable customer value.

Before proposing a large architectural change, explain the business or operational problem it solves.

---

## ✦ Long-term ambition

VIEP starts by helping professional firms **collect and manage evidence better**.

Over time, the platform aims to help organisations **search, understand and act on that evidence**—across documents, images, audio and video, with transparent permissions and traceable processing.

<div align="center">

### Collect with confidence. Understand with context.

**VIEP — Visual Intelligence & Evidence Platform**

<sub>Early-stage product vision · Roadmap subject to validation</sub>

</div>
 manage evidence better**.

Over time, the platform aims to help organisations **search, understand and act on that evidence**—across documents, images, audio and video, with transparent permissions and traceable processing.

<div align="center">

### Collect with confidence. Understand with context.

**VIEP — Visual Intelligence & Evidence Platform**

<sub>Early-stage product vision · Roadmap subject to validation</sub>

</div>
