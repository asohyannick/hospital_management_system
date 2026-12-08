# 🏥 Hospital Management System (HMS)

> A modern, secure and AI-assisted **Hospital Management Platform** built with **Java 25**, **Spring Boot 4.2.x** and **Angular 22**.
> Register, schedule, treat, test, dispense, admit, bill and care for your patients, all in one place. 🚀

👨‍💻 **Created and authored by [Asoh Yannick](#-author)**, Full Stack Java Developer (Spring Boot, Angular & Flutter).

![Java](https://img.shields.io/badge/Java-25-orange?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.2.x-6DB33F?logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16+-336791?logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-Cache-DC382D?logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?logo=docker&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-22-DD0031?logo=angular&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

---

## 📑 Table of Contents

1. [📖 Overview](#-overview)
2. [🎯 Business Requirements](#-business-requirements)
3. [🧰 Tech Stack](#-tech-stack)
4. [🏗️ Architecture](#️-architecture)
5. [📂 Project Structure](#-project-structure)
6. [⚙️ Getting Started](#️-getting-started)
7. [🔧 Configuration](#-configuration)
8. [🗄️ Database Migrations (Flyway)](#️-database-migrations-flyway)
9. [🔐 Security & Data Privacy](#-security--data-privacy)
10. [🤖 AI Features (Spring AI)](#-ai-features-spring-ai)
11. [📚 API Documentation](#-api-documentation)
12. [🧪 Testing](#-testing)
13. [🐳 Docker](#-docker)
14. [🤝 Developer Onboarding & Contribution Guide](#-developer-onboarding--contribution-guide)
15. [🩹 Troubleshooting](#-troubleshooting)
16. [🗺️ Roadmap](#️-roadmap)
17. [👨‍💻 Author](#-author)
18. [📄 License](#-license)

---

## 📖 Overview

HMS centralises everything a hospital needs to run its clinical and administrative operations: patient records, appointments, consultations, admissions, laboratory, radiology, pharmacy, billing, staff and inventory. It replaces paper files and disconnected tools with a single, auditable and secure platform, for one hospital or a network of facilities.

| Actor | 🎭 What they do |
|---|---|
| 🛡️ **Super Admin** | Configures the whole system, manages hospitals/branches, roles and settings |
| 🏢 **Hospital Admin** | Manages departments, staff, tariffs, reports and day-to-day operations |
| 🩺 **Doctor** | Consults patients, records diagnoses, prescribes, orders tests, manages admissions |
| 👩‍⚕️ **Nurse** | Records vitals, administers medication, manages ward care and bed status |
| 🛎️ **Receptionist** | Registers patients, books appointments, handles check-in and queues |
| 🧪 **Lab / Radiology Technician** | Processes test orders, records results and uploads reports |
| 💊 **Pharmacist** | Reviews prescriptions, dispenses medication and manages pharmacy stock |
| 💰 **Billing / Insurance Officer** | Generates invoices, handles payments, insurance claims and refunds |
| 🧑‍🤝‍🧑 **Patient** | Books appointments, views records, prescriptions, results and invoices |

---

## 🎯 Business Requirements

> 📝 This section is the **source of truth** for the product scope. Each module maps to a package/feature in the backend and a feature area in the Angular app. Mark items with ✅ when done. More modules will be added later.

### 🔐 1. Authentication & Authorization
- [ ] Email/password login with **JWT** access + refresh tokens 🔑
- [ ] Optional **Google sign-in** through Firebase Authentication 🔵 (patients only)
- [ ] Patient portal registration with email verification, plus forgot / reset password flow (email via Resend) 📧
- [ ] First-login password change for staff accounts
- [ ] **Role-based access control (RBAC)**: `SUPER_ADMIN`, `HOSPITAL_ADMIN`, `DOCTOR`, `NURSE`, `RECEPTIONIST`, `LAB_TECHNICIAN`, `PHARMACIST`, `BILLING_OFFICER`, `PATIENT`
- [ ] Method-level security (`@PreAuthorize`) and data-scope rules (a doctor sees **only patients under their care**, a patient sees **only their own record**)
- [ ] **Break-glass access** for emergencies: time-limited, reason required, always audited 🚨
- [ ] Account lock after repeated failed logins, logout and token revocation
- [ ] Optional 2FA (strongly recommended for clinical staff)

### 🧑‍🤝‍🧑 2. Patient Registration & Records
- [ ] Register, update, search and merge duplicate patients
- [ ] Demographics: name, date of birth, gender, contact details, address, next of kin, emergency contacts
- [ ] Unique **Medical Record Number (MRN)** generation
- [ ] Patient photo and identity documents (MinIO) 🖼️
- [ ] Allergies, chronic conditions, blood group and immunisation history
- [ ] Insurance and payer details (encrypted at rest) 🔒
- [ ] Consent forms and privacy preferences
- [ ] Bulk import/export of patients (CSV / Excel)

### 📅 3. Appointments & Scheduling
- [ ] Doctor schedules, working hours, leave and slot duration
- [ ] Book, reschedule and cancel appointments (staff or patient portal)
- [ ] **Double-booking prevention** for doctors and resources
- [ ] Appointment types: consultation, follow-up, procedure, telemedicine
- [ ] Walk-in registration and **queue / token management** 🎫
- [ ] Reminders by email (SMS future) and no-show tracking
- [ ] Appointment calendar by doctor, department and room 🗓️

### 🩺 4. Outpatient Consultations (OPD)
- [ ] Triage and vital signs (temperature, BP, pulse, SpO₂, weight, height, BMI)
- [ ] Chief complaint, history, examination notes and clinical findings
- [ ] Diagnoses coded with **ICD-10** (or ICD-11)
- [ ] Treatment plans and follow-up scheduling
- [ ] Referrals to specialists and other facilities
- [ ] Medical certificates and sick notes (PDF) 📄
- [ ] Structured notes with amendment history (nothing silently overwritten)

### 🛏️ 5. Inpatient Care (IPD), Wards & Beds
- [ ] Admission, transfer and discharge workflow
- [ ] Ward, room and bed management with real-time bed status (`AVAILABLE`, `OCCUPIED`, `CLEANING`, `RESERVED`, `OUT_OF_SERVICE`)
- [ ] Doctor rounds and nursing notes
- [ ] Medication administration record (MAR) ✅
- [ ] Vital signs charts and care plans
- [ ] Discharge summary generation (PDF)
- [ ] Bed occupancy dashboard

### 🚑 6. Emergency & Operating Theatre
- [ ] Emergency registration with **triage level** (resuscitation, emergent, urgent, less urgent, non-urgent)
- [ ] Unknown / unidentified patient registration, merged later
- [ ] Surgery scheduling with theatre, surgeon, anaesthetist and team
- [ ] Pre-operative checklist, operative notes and post-operative care
- [ ] Theatre utilisation and turnover tracking
- [ ] Ambulance dispatch log (future)

### 💊 7. Prescriptions & Pharmacy
- [ ] Electronic prescriptions with drug, dose, route, frequency and duration
- [ ] **Allergy and drug-interaction warnings** at prescribing time ⚠️
- [ ] Pharmacist verification and dispensing workflow
- [ ] Pharmacy stock, batches, **expiry tracking** and low-stock alerts ⏰
- [ ] Controlled-substance register with extra audit
- [ ] Return and wastage records
- [ ] Printable prescription labels and receipts

### 🧪 8. Laboratory
- [ ] Test catalogue with reference ranges and turnaround times
- [ ] Doctor test orders and sample collection with barcode / ID
- [ ] Result entry, validation and **critical-value alerts** 🚨
- [ ] Result reports (PDF) stored in MinIO and released to doctor and patient
- [ ] Sample tracking from collection to result
- [ ] External lab referrals (future)
- [ ] Lab instrument integration (future)

### 🩻 9. Radiology & Imaging
- [ ] Imaging orders (X-ray, ultrasound, CT, MRI)
- [ ] Scheduling of imaging equipment and rooms
- [ ] Radiologist reports with attached images and documents (MinIO)
- [ ] Report status: `ORDERED → SCHEDULED → PERFORMED → REPORTED`
- [ ] PACS / DICOM integration (future)

### 💳 10. Billing, Insurance & Payments
- [ ] Service and tariff catalogue (consultations, procedures, beds, tests, medication)
- [ ] Automatic charge capture from consultations, admissions, lab, radiology and pharmacy
- [ ] Invoices with taxes, discounts and package pricing
- [ ] Deposits, partial payments and refunds
- [ ] Cash, card, mobile money and bank transfer; online payments via a gateway (e.g. **Stripe**) 💵
- [ ] **Insurance claims**: pre-authorisation, submission, approval, rejection and settlement
- [ ] Automatic **invoice generation (PDF)** stored in MinIO 🧾
- [ ] Idempotent payment handling and webhooks
- [ ] Outstanding balance and receivables reports

### 📦 11. Inventory & Procurement
- [ ] Medical supplies, consumables, equipment and linen stock
- [ ] Stock in / out movements with batch and expiry
- [ ] Department requisitions and approvals
- [ ] Suppliers and purchase orders
- [ ] Low-stock and expiry alerts
- [ ] Equipment register with maintenance and calibration schedules 🔧

### 👥 12. Staff & Departments
- [ ] Departments, specialities and wards
- [ ] Staff profiles with licences, registration numbers and **licence expiry reminders**
- [ ] Doctor specialities, consultation fees and availability
- [ ] Shift rosters (doctors, nurses, support staff) and on-call schedules
- [ ] Staff clock-in / clock-out
- [ ] Credentials and qualification documents (MinIO)

### 📁 13. Documents & Medical Records Management
- [ ] Patient documents: referral letters, scans, consent forms, reports (MinIO)
- [ ] Document categories, versioning and retention rules
- [ ] Secure access with **pre-signed URLs**
- [ ] Digital signatures and consent acknowledgement ✍️
- [ ] Patient record export (PDF / structured) for transfers and data requests

### 📣 14. Notifications & Communication
- [ ] Transactional emails via **Resend** (appointment confirmation and reminder, results ready, invoice ready)
- [ ] In-app notifications for staff (new lab result, critical value, bed ready, low stock)
- [ ] Patient notifications for upcoming appointments and prescriptions due
- [ ] Hospital announcements and health tips
- [ ] SMS / WhatsApp notifications (future)

### 🌐 15. Patient Portal & Telemedicine
- [ ] Patients view appointments, visit summaries, prescriptions, results and invoices
- [ ] Online appointment booking and cancellation
- [ ] Secure messaging with care team (future)
- [ ] Video consultation (future) 🎥
- [ ] Family / dependant profiles managed by one account

### 🤖 16. AI-Powered Features (Spring AI)
- [ ] Patient assistant chatbot: hospital info, visiting hours, preparation instructions, appointment help 💬
- [ ] Visit and discharge summary drafting for clinician review ✍️
- [ ] Clinical note summarisation and structured-note suggestions
- [ ] Plain-language explanations of lab results for patients (clinician-approved)
- [ ] Suggested ICD-10 codes and billing code hints (assistive only)
- [ ] No-show prediction and bed-demand forecasting (future)

### 📊 17. Reporting & Analytics
- [ ] Patient volume (OPD / IPD / emergency) and demographics
- [ ] Bed occupancy, average length of stay and readmission rate
- [ ] Doctor and department workload
- [ ] Lab and radiology turnaround times
- [ ] Pharmacy consumption and expiry loss
- [ ] Revenue, receivables and insurance claim status
- [ ] Disease and diagnosis statistics for health authority reporting
- [ ] Export to CSV / Excel / PDF

### 🛠️ 18. System Administration
- [ ] Manage roles, permissions and system settings
- [ ] Configurable tariffs, currencies, taxes, working hours and clinical code sets
- [ ] **Audit logs** of every access to and change of patient data (who, what, when, why) 📜
- [ ] Data backup, disaster recovery and retention policies
- [ ] HL7 FHIR API / interoperability settings (future)

### 🧱 19. Non-Functional Requirements
- [ ] **Security**: OWASP Top 10, input validation, rate limiting, CORS, secrets from environment
- [ ] **Privacy & compliance**: encryption of sensitive fields, least-privilege access, consent management, and alignment with applicable health-data law (e.g. HIPAA, GDPR)
- [ ] **Safety**: clinical data is never silently overwritten; corrections create new versions
- [ ] **Performance**: Redis caching, pagination, indexed queries, fast patient search
- [ ] **Reliability**: transactional clinical and billing operations, idempotent operations
- [ ] **Availability**: backup strategy and a documented downtime procedure
- [ ] **Observability**: structured logging, Actuator health and metrics
- [ ] **Quality**: ≥ 80 % unit-test coverage on services
- [ ] **Scalability**: stateless API, horizontally scalable via Docker

### ➕ 20. Future Modules *(to be added)*
- [ ] _Reserved for upcoming business requirements_

---

## 🧰 Tech Stack

| Layer | 🔧 Technology | 🎯 Purpose |
|---|---|---|
| ☕ Language | **Java 25** | Core language |
| 🌱 Framework | **Spring Boot 4.2.x** | Application framework |
| 🛡️ Security | **Spring Security + JWT** | AuthN / AuthZ |
| 🔵 Social login | **Firebase** | Google authentication (optional, patients) |
| 🐘 Database | **PostgreSQL** | Primary datastore |
| 🛫 Migrations | **Flyway** | Versioned schema changes |
| ⚡ Cache | **Redis** | Caching & rate-limit counters |
| 🗂️ Storage | **MinIO** (S3-compatible) | Reports, scans, consent forms, invoices, photos |
| 💳 Payments | **Stripe** (optional) | Online payments and refunds |
| 📧 Email | **Resend API** | Transactional email |
| 🤖 AI | **Spring AI** | Patient assistant & drafting features |
| 📘 API docs | **OpenAPI / Swagger UI** (springdoc) | Interactive documentation |
| ✂️ Boilerplate | **Lombok** | Reduce getters/setters/builders |
| 🧪 Testing | **JUnit 6 + Mockito** | Unit & slice tests |
| 🐳 DevOps | **Docker / Docker Compose** | Local & deployment environments |
| 🅰️ Frontend | **Angular 22** | Staff dashboards and patient portal |
| 🔨 Build | **Maven** (wrapper included) | Build & dependencies |

---

## 🏗️ Architecture

```
                    ┌─────────────────────────┐
                    │      Angular 22 SPA     │
                    │ (Clinical Staff / Patient)│
                    └────────────┬────────────┘
                                 │ HTTPS + JWT
                    ┌────────────▼────────────┐
                    │  Spring Boot 4.2 API    │
                    │ Controller → Service →  │
                    │ Repository  (+ DTO/Mapper)
                    └───┬─────┬─────┬─────┬───┘
        ┌───────────────┘     │     │     └───────────────┐
 ┌──────▼─────┐  ┌────────────▼┐ ┌──▼─────────┐   ┌───────▼────────┐
 │ PostgreSQL │  │    Redis    │ │   MinIO    │   │ External APIs  │
 │  + Flyway  │  │   (cache)   │ │  (files)   │   │ Resend·Firebase│
 └────────────┘  └─────────────┘ └────────────┘   │ Stripe·AI LLM  │
                                                  └────────────────┘
```

**Layered design:** `controller` (HTTP) → `service` (business rules, transactions) → `repository` (Spring Data JPA) → `entity` (database). Data crosses the API boundary only as `dto` objects, converted by `mapper` classes.

---

## 📂 Project Structure

```
hospital-management-system/
├── 📁 .mvn/                          # Maven wrapper config
├── 📁 src/
│   ├── 📁 main/
│   │   ├── 📁 java/com/asohComplex/hms/
│   │   │   ├── 📁 config/            # Security, CORS, Redis, MinIO, OpenAPI, Stripe, AI beans
│   │   │   ├── 📁 constant/          # Enums & constants (roles, appointment/admission status, etc.)
│   │   │   ├── 📁 controller/        # REST controllers (thin, no business logic)
│   │   │   ├── 📁 dto/               # Request / response objects
│   │   │   ├── 📁 entity/            # JPA entities
│   │   │   ├── 📁 exception/         # Custom exceptions + global exception handler
│   │   │   ├── 📁 mapper/            # Entity ⇄ DTO mappers
│   │   │   ├── 📁 repository/        # Spring Data JPA repositories
│   │   │   ├── 📁 service/           # Business logic (interfaces + implementations)
│   │   │   ├── 📁 utils/             # Helpers (JWT, date, file, billing & BMI calculators…)
│   │   │   └── 📄 HmsApplication.java
│   │   └── 📁 resources/
│   │       ├── 📁 db/migration/      # Flyway SQL scripts (V1__init.sql, ...)
│   │       ├── 📁 static/
│   │       ├── 📁 templates/         # Email, invoice, prescription & report templates
│   │       ├── 📄 application.yaml           # Shared config
│   │       ├── 📄 application-local.yaml     # Developer machine
│   │       ├── 📄 application-dev.yaml       # Shared dev server
│   │       ├── 📄 application-test.yaml      # Automated tests
│   │       └── 📄 application-prod.yaml      # Production
│   └── 📁 test/                      # JUnit 6 + Mockito tests (mirrors main packages)
├── 📄 pom.xml
├── 📄 mvnw / mvnw.cmd
└── 📄 README.md
```

> 🅰️ The Angular app lives in its **own folder/repository** (for example `hms-ui/`) and talks to this API over REST.
> 📌 Adjust the base package (`com.asohComplex.hms`) and application class name to match your project.

---

## ⚙️ Getting Started

### ✅ Prerequisites

| Tool | Version | Check |
|---|---|---|
| ☕ JDK | **25** | `java -version` |
| 🔨 Maven | 3.9+ (or use `./mvnw`) | `mvn -v` |
| 🐳 Docker & Compose | latest | `docker -v` |
| 🌿 Node.js (frontend) | version required by Angular 22 | `node -v` |
| 🔧 Git | latest | `git --version` |
| 💡 IDE | IntelliJ IDEA (Lombok plugin + annotation processing **enabled**) | |

### 🚀 Quick Start

```bash
# 1️⃣ Clone
git clone <your-repository-url>
cd hospital-management-system

# 2️⃣ Start infrastructure (PostgreSQL, Redis, MinIO)
docker compose up -d postgres redis minio

# 3️⃣ Create your local env file
cp .env.example .env        # then fill in the values (see Configuration)

# 4️⃣ Run the API with the "local" profile
./mvnw spring-boot:run -Dspring-boot.run.profiles=local
```

Windows PowerShell:

```powershell
.\mvnw.cmd spring-boot:run "-Dspring-boot.run.profiles=local"
```

The API starts on **http://localhost:8080** 🎉

| 🔗 Service | URL |
|---|---|
| API | http://localhost:8080 |
| Swagger UI | http://localhost:8080/swagger-ui.html |
| OpenAPI JSON | http://localhost:8080/v3/api-docs |
| MinIO Console | http://localhost:9001 |

### 🅰️ Run the Frontend

```bash
cd hms-ui
npm install
ng serve          # http://localhost:4200
```

### ▶️ Running from IntelliJ
1. Open **Run → Edit Configurations → your Spring Boot application**
2. Set **Active profiles** to `local`
3. Load environment variables from your `.env` (EnvFile plugin) or paste them into **Environment variables**

> ⚠️ Use **synthetic test data only** in local and dev environments. Never copy real patient data into a developer machine.

---

## 🔧 Configuration

Configuration is driven by **Spring profiles** and **environment variables**. 🔒 **Never commit secrets.**

### 🌍 Profiles

| Profile | Use |
|---|---|
| `local` | Your laptop with Docker services |
| `dev` | Shared development server |
| `test` | Automated tests |
| `prod` | Production |

> ⚠️ If the app stops with *"Failed to determine a suitable driver class"*, no datasource was configured. Activate a profile (for example `local`) or set the `DB_*` variables below.

### 🔑 Environment Variables

```dotenv
# 🐘 Database
DB_HOST=localhost
DB_PORT=5432
DB_NAME=hms
DB_USER=postgres
DB_PASSWORD=change_me

# ⚡ Redis
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=

# 🗂️ MinIO
MINIO_ENDPOINT=http://localhost:9000
MINIO_ACCESS_KEY=minioadmin
MINIO_SECRET_KEY=change_me
MINIO_BUCKET=hms-files

# 🔐 JWT
JWT_SECRET=use_a_long_random_base64_secret
JWT_ACCESS_EXPIRATION_MS=900000
JWT_REFRESH_EXPIRATION_MS=604800000

# 🔒 Field-level encryption key for sensitive data (national IDs, insurance numbers, clinical notes)
DATA_ENCRYPTION_KEY=use_a_32_byte_random_key

# 💳 Stripe (optional)
STRIPE_SECRET_KEY=sk_test_xxx
STRIPE_WEBHOOK_SECRET=whsec_xxx

# 📧 Resend
RESEND_API_KEY=re_xxx
MAIL_FROM=no-reply@yourdomain.com

# 🔵 Firebase (optional, service account JSON path)
FIREBASE_CREDENTIALS_PATH=./secrets/firebase-service-account.json

# 🤖 Spring AI (example: OpenAI-compatible provider)
SPRING_AI_API_KEY=xxx
```

> 💡 Add `.env` and `secrets/` to `.gitignore`. Commit only `.env.example` with fake values.

---

## 🗄️ Database Migrations (Flyway)

- Scripts live in `src/main/resources/db/migration`
- Naming: `V<version>__<description>.sql` → e.g. `V1__create_patients_and_appointments.sql`
- ✅ **Never edit** a migration that has been merged; create a new version instead
- ✅ Hibernate DDL should be `validate` (or `none`), never `update`
- ✅ One logical change per migration; include indexes and constraints

The example below also shows how PostgreSQL can **prevent overlapping appointments** for the same doctor with an exclusion constraint:

```sql
-- V1__create_patients_and_appointments.sql
CREATE EXTENSION IF NOT EXISTS btree_gist;

CREATE TABLE patients (
    id            BIGSERIAL PRIMARY KEY,
    mrn           VARCHAR(30)  NOT NULL UNIQUE,   -- Medical Record Number
    first_name    VARCHAR(100) NOT NULL,
    last_name     VARCHAR(100) NOT NULL,
    date_of_birth DATE         NOT NULL,
    gender        VARCHAR(20),
    phone         VARCHAR(30),
    email         VARCHAR(255),
    blood_group   VARCHAR(5),
    status        VARCHAR(30)  NOT NULL DEFAULT 'ACTIVE',
    created_at    TIMESTAMP    NOT NULL DEFAULT NOW()
);

CREATE TABLE appointments (
    id          BIGSERIAL PRIMARY KEY,
    patient_id  BIGINT      NOT NULL REFERENCES patients(id),
    doctor_id   BIGINT      NOT NULL,
    starts_at   TIMESTAMPTZ NOT NULL,
    ends_at     TIMESTAMPTZ NOT NULL,
    status      VARCHAR(30) NOT NULL DEFAULT 'SCHEDULED',
    reason      VARCHAR(500),
    created_at  TIMESTAMP   NOT NULL DEFAULT NOW(),
    CHECK (ends_at > starts_at),
    -- a doctor cannot have two active appointments at overlapping times
    EXCLUDE USING gist (
        doctor_id WITH =,
        tstzrange(starts_at, ends_at, '[)') WITH &&
    ) WHERE (status NOT IN ('CANCELLED', 'NO_SHOW'))
);
```

---

## 🔐 Security & Data Privacy

Patient data is among the most sensitive data that exists. 🛡️ Treat it accordingly, and follow the health-data laws that apply where you operate (for example HIPAA or GDPR).

- 🔑 **JWT**: short-lived access token + refresh token; stateless sessions
- 🛡️ **RBAC + data scoping**: roles enforced with `@PreAuthorize`, plus care-team, department and ownership checks in services
- 🚨 **Break-glass**: emergency access outside normal scope needs a reason, expires quickly and triggers a review
- 🔒 **Encryption**: national IDs, insurance numbers and sensitive clinical fields encrypted at rest (field-level); TLS everywhere in transit
- 💳 **Card data**: never store raw card numbers or CVV; use the payment gateway's tokens
- 🧂 Passwords hashed with **BCrypt**
- 🌐 CORS restricted to known frontend origins
- ✅ Bean Validation on every request DTO
- 📜 **Audit trail** for every **read**, create, update and delete of patient records, prescriptions, results and billing (who, what, when, why)
- 🚫 Never log tokens, passwords, diagnoses, lab values or personal identifiers
- 🧯 Rate limiting on login, password-reset and public booking endpoints (Redis counters)
- 🪝 Verify payment webhook signatures and process them idempotently
- 🗑️ Support patient data access, export and correction requests in line with privacy regulations, and respect legal retention periods for medical records
- 🔗 Private documents (reports, scans, invoices) are served via **short-lived pre-signed URLs**
- 🧪 Use anonymised or synthetic data outside production

---

## 🤖 AI Features (Spring AI)

- Provider and model are configured through `spring.ai.*` properties and environment variables
- Keep prompts in dedicated classes/resources, not scattered in services
- ⚠️ **Never send identifiable patient data (names, MRN, IDs, diagnoses linked to a person) to an external model** unless it is de-identified and your organisation has approved the provider and a data-processing agreement
- AI is **assistive only**. It does **not** diagnose, prescribe or make treatment decisions: a qualified clinician reviews and approves every AI-generated summary, suggestion or explanation
- Label AI-generated content clearly in the UI and keep a record of what was generated and who approved it
- The patient chatbot answers only from approved hospital information, avoids medical advice, and directs urgent cases to emergency services or staff
- Wrap AI calls with timeouts and graceful fallbacks, since AI must never block clinical workflows

---

## 📚 API Documentation

Interactive docs are generated automatically by **springdoc OpenAPI**:

- 🌐 Swagger UI → `http://localhost:8080/swagger-ui.html`
- 📄 OpenAPI spec → `http://localhost:8080/v3/api-docs`

Annotate controllers with `@Tag`, `@Operation` and `@ApiResponse` so every endpoint is documented. Click **Authorize** in Swagger UI and paste your JWT to test protected endpoints. 🔓

---

## 🧪 Testing

```bash
./mvnw test                 # run all unit tests
./mvnw verify               # tests + packaging checks
./mvnw test -Dtest=AppointmentServiceTest   # a single class
```

**Guidelines**
- 🧱 Unit-test the **service layer** with **JUnit 6 + Mockito** (`@ExtendWith(MockitoExtension.class)`, `@Mock`, `@InjectMocks`)
- 🧾 Name tests clearly: `shouldRejectAppointment_whenDoctorSlotIsTaken()`
- 📐 Follow **Arrange → Act → Assert**
- 🧮 Test billing, tariff, insurance co-pay and dosage-related calculations with many edge cases (paediatric weights, partial payments, rounding, time zones)
- 🔐 Test access rules: a doctor cannot read an unrelated patient, a patient cannot read another patient, break-glass is audited
- 🔁 Test concurrent booking attempts for the same doctor and slot
- 🚫 No real network calls (Resend, Firebase, Stripe and AI must be mocked)
- 🎯 Target **≥ 80 %** coverage on services
- 🌐 Use `application-test.yaml` for test configuration

---

## 🐳 Docker

Example `docker-compose.yml` for the local infrastructure:

```yaml
services:
  postgres:
    image: postgres:16
    environment:
      POSTGRES_DB: hms
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: change_me
    ports: ["5432:5432"]
    volumes: [pgdata:/var/lib/postgresql/data]

  redis:
    image: redis:7
    ports: ["6379:6379"]

  minio:
    image: minio/minio
    command: server /data --console-address ":9001"
    environment:
      MINIO_ROOT_USER: minioadmin
      MINIO_ROOT_PASSWORD: change_me
    ports: ["9000:9000", "9001:9001"]
    volumes: [miniodata:/data]

volumes:
  pgdata:
  miniodata:
```

Build the API image:

```bash
./mvnw clean package -DskipTests
docker build -t hms-api .
```

---

## 🤝 Developer Onboarding & Contribution Guide

Welcome to the team! 🎉 Follow this guide to get productive quickly.

### 🗓️ Your First Day Checklist

- [ ] ☕ Install JDK 25, Docker, Git, IntelliJ IDEA
- [ ] 🔌 Install IntelliJ plugins: **Lombok**, **EnvFile**, **Docker**
- [ ] 🔓 Enable **Annotation Processing** (*Settings → Build → Compiler → Annotation Processors*)
- [ ] 📥 Clone the repository and start Docker services
- [ ] 🔑 Ask a teammate for your `.env` values (Resend key, Stripe test key, Firebase service account, AI key…)
- [ ] 🔏 Read the data-privacy rules and sign the team's confidentiality agreement
- [ ] ▶️ Run the app with the `local` profile and open Swagger UI
- [ ] 🧪 Run `./mvnw test` and make sure everything is green
- [ ] 📖 Read the [Business Requirements](#-business-requirements) and this guide
- [ ] 🐞 Pick a ticket labelled `good first issue`

### 🌿 Branching Strategy

| Branch | Purpose |
|---|---|
| `main` | Production-ready code 🚦 |
| `develop` | Integration branch |
| `feature/<ticket>-short-name` | New features, e.g. `feature/HMS-21-lab-results` |
| `bugfix/<ticket>-short-name` | Bug fixes |
| `hotfix/<ticket>-short-name` | Urgent production fixes |

### 💬 Commit Convention ([Conventional Commits](https://www.conventionalcommits.org))

```
feat(appointment): prevent overlapping slots for a doctor
fix(auth): refresh token not rotated on login
docs(readme): update setup guide
test(billing): cover insurance co-pay calculation
refactor(patient): extract MRN generator
chore(deps): bump springdoc version
```

### 🔄 Contribution Workflow

1. 🍴 Create a branch from `develop`
2. 💻 Implement the change, following the standards below
3. 🧪 Add or update **unit tests**
4. 🗄️ Add a **new Flyway migration** if the schema changes
5. 📚 Update Swagger annotations and this README if behaviour changes
6. ✅ Run `./mvnw clean verify` locally
7. 📤 Push and open a **Pull Request** into `develop`
8. 👀 Get at least **1–2 approvals**, resolve comments
9. 🔀 Squash-merge once CI is green

### 🧑‍💻 Coding Standards

- 🧱 **Layering**: controllers stay thin; business logic belongs in `service`; no repositories in controllers
- 📦 **Never expose entities** in API responses; always use DTOs
- ✂️ Use Lombok (`@Getter`, `@Builder`, `@RequiredArgsConstructor`); avoid `@Data` on JPA entities
- 💉 Prefer **constructor injection**, never field `@Autowired`
- 🚨 Throw **custom exceptions** handled by the global `@RestControllerAdvice`
- ✅ Validate input with `@Valid` and Bean Validation annotations
- 🔄 Use `@Transactional` on service methods that modify data
- 🧮 Use `BigDecimal` for money, doses and lab values, never `double`; keep **units** explicit (mg, ml, mmol/L)
- 🌍 Store timestamps in UTC (convert to the facility's time zone for display) and dates of birth as `LocalDate`
- 🔎 Check **who is asking** in every service method that returns patient data (data scoping), and write an audit entry for reads of clinical data
- 📝 Clinical records are **append-only**: corrections create a new version with author and timestamp, never an overwrite or hard delete
- 🏷️ Naming: classes `PascalCase`, methods/variables `camelCase`, constants `UPPER_SNAKE_CASE`, tables `snake_case`
- 📝 Keep methods small; comment the *why*, not the *what*
- 🔒 Never hard-code secrets or commit credentials

### 🌐 API Conventions

- Base path: `/api/v1/...`
- Nouns, plural resources: `/api/v1/patients`, `/api/v1/appointments/{id}`
- Correct HTTP verbs and status codes (`201` on create, `204` on delete, `404`, `409` for scheduling conflicts, `422`)
- Paginate lists: `?page=0&size=20&sort=createdAt,desc`
- Consistent error body:

```json
{
  "timestamp": "2026-12-08T17:00:00Z",
  "status": 409,
  "error": "Conflict",
  "message": "Doctor 17 already has an appointment between 09:00 and 09:30",
  "path": "/api/v1/appointments"
}
```

### ⚡ Caching Rules (Redis)

- Cache **read-heavy, rarely changing** data (departments, tariffs, test catalogue, drug catalogue, ICD codes)
- Always set a **TTL**
- **Evict** the cache when the underlying data changes (`@CacheEvict` / `@CachePut`)
- Keep appointment availability and bed status TTLs very short, or evict on every change
- **Never cache patient or clinical data** without a user-scoped key and a short TTL

### 🗂️ File Upload Rules (MinIO)

- Validate content type and size before upload
- Store files under structured keys: `patients/{patientId}/lab-reports/{uuid}.pdf`, `patients/{patientId}/imaging/{uuid}.pdf`
- Use opaque keys: no names or national IDs in file paths
- Save only the object key in the database
- Serve private documents through **pre-signed URLs** with short expiry, after an access check and audit entry

### ✅ Pull Request Checklist

- [ ] The code compiles and `./mvnw clean verify` passes
- [ ] Unit tests added or updated
- [ ] No secrets, debug prints or commented-out code
- [ ] No patient data in logs, test fixtures or screenshots
- [ ] Flyway migration added (if the schema changed)
- [ ] Swagger documentation updated
- [ ] Access rules (roles, data scope) and audit logging reviewed for new endpoints
- [ ] Clinical and billing flows checked for concurrency and idempotency
- [ ] README or docs updated (if needed)
- [ ] PR description explains **what** and **why**, with linked ticket

### 🏁 Definition of Done

A task is done when it is **implemented**, **tested**, **documented**, **reviewed**, **merged**, and the acceptance criteria in its ticket are met. ✅

### 🆘 Getting Help

- 💬 Ask in the team chat channel before being blocked for more than 30 minutes
- 🐞 Report bugs with: steps to reproduce, expected vs actual result, logs (with no patient data)
- 🔐 Report security issues and suspected data exposure **privately** to the maintainers, not in public issues

---

## 🩹 Troubleshooting

| ❗ Problem | 💡 Fix |
|---|---|
| `Failed to configure a DataSource` / app exits with code 1 | No active profile or missing DB variables. Run with `-Dspring-boot.run.profiles=local` and check `DB_*` values |
| Maven cannot resolve dependencies / HTTP 500 from a corporate Nexus | Build with a Central-only settings file: `mvn -s %USERPROFILE%\.m2\settings-central.xml clean install -U` |
| `[WARNING] ... failed to transfer ... HTTP Status: 401` for Flyway/GitHub/Red Gate feeds | Harmless; Maven falls back to Maven Central |
| Lombok getters/builders not found | Install the Lombok plugin and enable annotation processing |
| Flyway checksum mismatch | A merged migration was edited. Restore it and add a new migration instead |
| `gist operator class` / `tstzrange` error in migration | Enable the extension first: `CREATE EXTENSION IF NOT EXISTS btree_gist;` |
| `409 Conflict` when booking an appointment | The doctor already has an appointment in that slot; choose another time |
| `403 Forbidden` when opening a patient record | The user is outside the patient's care team or scope; use a permitted role or the audited break-glass flow |
| Stripe webhook returns 400 | Check `STRIPE_WEBHOOK_SECRET` and that the raw request body is used for signature verification |
| Port 5432/6379/9000 already in use | Stop the conflicting service or change the mapped port in `docker-compose.yml` |
| 403 when pushing to GitHub | Git is using another cached account. Clear the credential in Windows Credential Manager and sign in with the right one |
| 401 on Swagger requests | Click **Authorize** and paste a valid JWT |

---

## 🗺️ Roadmap

- [ ] 🧱 Foundation: security, users, roles, global error handling, audit logs
- [ ] 🧑‍🤝‍🧑 Patient registration and records
- [ ] 📅 Appointments, queues and 🩺 outpatient consultations
- [ ] 🧪 Laboratory, 🩻 radiology and 💊 pharmacy
- [ ] 🛏️ Inpatient care, wards, beds and 🚑 emergency
- [ ] 💳 Billing, insurance and payments
- [ ] 📦 Inventory and 👥 staff rosters
- [ ] 🌐 Patient portal and telemedicine
- [ ] 🤖 AI assistant and clinician drafting tools
- [ ] 📊 Analytics & reporting
- [ ] 🔌 HL7 FHIR interoperability and PACS integration
- [ ] 🚢 CI/CD pipeline & production deployment
- [ ] ➕ _More business requirements to be added_

---

## 👨‍💻 Author

**Asoh Yannick**: Full Stack Java Developer (Spring Boot, Angular and Flutter), creator and author of this project. 🌟

| 🔗 | Details |
|---|---|
| 🧑‍💻 Role | Creator, author & lead developer |
| 🛠️ Expertise | Spring Boot · Angular · Flutter |
| 🐙 GitHub | `https://github.com/asohyannick/` |
| 💼 LinkedIn | `https://linkedin.com/in/asohyannickk/` |
| 📧 Contact | `<your-email>` |

> 🙌 Contributions are welcome. Follow the [contribution guide](#-developer-onboarding--contribution-guide) to join the project.

---

## 📄 License

Distributed under the **MIT License**. See `LICENSE` for details.

---

<p align="center">Built with ❤️ by <strong>Asoh Yannick</strong> using Spring Boot & Angular · Happy coding! 🚀</p>