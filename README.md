# Veloce Warranty Claim Processing System

A Salesforce-native application for **Veloce Motors India** (fictional) that manages the complete warranty claim lifecycle from vehicle/warranty registration through claim submission, eligibility validation, duplicate detection, inspection, manager approval, reimbursement, and closure.

The system enforces business rules in backend Apex (bulkified, sharing-aware, `USER_MODE` SOQL/DML), complements them with declarative validation rules, flows, and an approval process, and exposes four Lightning Web Components plus reports and a dashboard.

---

## Table of Contents

- [Key Features](#key-features)
- [Architecture](#architecture)
- [Data Model](#data-model)
- [Project Structure](#project-structure)
- [Business Rules & Configuration](#business-rules--configuration)
- [Backend (Apex)](#backend-apex)
- [Automation](#automation)
- [Lightning Web Components](#lightning-web-components)
- [Security Model](#security-model)
- [Reports & Dashboard](#reports--dashboard)
- [Setup, Deployment & Verification](#setup-deployment--verification)
- [Test Results & Coverage](#test-results--coverage)
- [Documentation](#documentation)
- [Current Status & Known Gaps](#current-status--known-gaps)

---

## Key Features

- **End-to-end claim lifecycle**: `Draft / Submitted -> Under Review -> Inspection Pending -> Approved / Rejected -> Paid -> Closed`.
- **Backend eligibility validation**: verifies warranty existence and active status, vehicle-to-warranty match, claim date within coverage dates, and requested amount against the configured coverage cap.
- **Duplicate claim prevention**: blocks open claims for the same vehicle and issue category within a configurable day window.
- **Configurable thresholds**: approval threshold, duplicate window, and max claim percentage live in the `Warranty_Claim_Config__mdt` Custom Metadata Type (no hard-coded business limits in logic).
- **Automated rollups and status transitions**: inspection inserts stamp `Inspection_Count__c` and move claims to `Inspection Pending`; processed payments aggregate `Total_Paid_Amount__c` and move claims to `Paid`.
- **Approval gating**: high-value claims are flagged for manager approval (`Requires_Manager_Approval__c`) and routed through an approval process.
- **Persona-based security**: role hierarchy, permission sets, org-wide defaults, and sharing rules for Administrator, Dealer Employee, Service Inspector, and Warranty Manager.
- **Operational UI**: dashboard, claim registration form, inspection interface, status tracker, guided screen flow, and standard reports/dashboard metadata.

---

## Architecture

```mermaid
flowchart LR
    UI[Lightning Web Components<br/>Dashboard · Registration · Inspection · Tracker] --> CTRL[WarrantyClaimController<br/>thin @AuraEnabled entry point]
    FLOW[Flows & Approval Process<br/>Defaults · Routing · Submission · Manager Approval] --> OBJ[Custom Objects & Triggers]
    CTRL --> SVC[WarrantyClaimService<br/>eligibility · duplicates · transitions · closure]
    OBJ --> HANDLER[Trigger Handlers]
    HANDLER --> SVC
    SVC --> SEL[WarrantyClaimSelector<br/>bulk SOQL]
    SVC --> CFG[ClaimConfigService<br/>Custom Metadata config]
    SEL --> DB[(Salesforce Data Model)]
    CFG --> MDT[(Warranty_Claim_Config__mdt)]
    SVC --> DB
```

**Layering conventions**

| Layer | Component | Responsibility |
|---|---|---|
| Presentation | 4 LWC bundles, FlexiPages, custom app/tabs | User interaction, toast/error states |
| Entry points | `WarrantyClaimController` | `@AuraEnabled` methods, `Security.stripInaccessible`, friendly `AuraHandledException` |
| Business logic | `WarrantyClaimService`, `WarrantyClaimTriggerHandler` | Validation, duplicate detection, eligibility, status transitions, closure rules, rollup side effects |
| Data access | `WarrantyClaimSelector` | Centralized `WITH USER_MODE` SOQL |
| Configuration | `ClaimConfigService` | Reads active `Warranty_Claim_Config__mdt` with safe fallback defaults |
| Test support | `WarrantyClaimTestDataFactory` | Reusable fictional test data |
| Declarative | Validation rules, 3 flows, approval process | Simple constraints, defaults, task routing, guided intake, manager review |

---

## Data Model

Reuses standard `Account`, `Contact`, `Product2`, and `Asset` objects and adds four custom objects plus one Custom Metadata Type.

```mermaid
erDiagram
    ACCOUNT ||--o{ ASSET : customer_owns
    ACCOUNT ||--o{ CONTACT : has
    PRODUCT2 ||--o{ ASSET : model_of
    ASSET ||--o{ WARRANTY__C : covered_by
    WARRANTY__C ||--o{ WARRANTY_CLAIM__C : has
    ASSET ||--o{ WARRANTY_CLAIM__C : for_vehicle
    ACCOUNT ||--o{ WARRANTY_CLAIM__C : submitted_by
    WARRANTY_CLAIM__C ||--o{ CLAIM_INSPECTION__C : inspected_by_record
    WARRANTY_CLAIM__C ||--o{ CLAIM_PAYMENT__C : paid_by
    USER ||--o{ CLAIM_INSPECTION__C : inspector

    WARRANTY__C {
        Name WarrantyNumber_WR
        Vehicle__c Asset
        Customer__c Account
        Dealer__c Account
        Start_Date__c Date
        End_Date__c Date
        Coverage_Type__c Picklist
        Coverage_Limit__c Currency
        Status__c Picklist
        Is_Active__c Formula
    }
    WARRANTY_CLAIM__C {
        Name ClaimNumber_CLM
        Warranty__c Warranty
        Vehicle__c Asset
        Customer__c Account
        Dealer__c Account
        Claim_Date__c Date
        Issue_Category__c Picklist
        Issue_Description__c LongText
        Requested_Amount__c Currency
        Approved_Amount__c Currency
        Total_Paid_Amount__c Rollup
        Inspection_Count__c Rollup
        Claim_Age_Days__c Formula
        Claim_Priority__c Picklist
        Status__c Picklist
        Rejection_Reason__c LongText
        Eligibility_Notes__c LongText
        Is_Duplicate_Suspected__c Checkbox
        Requires_Manager_Approval__c Checkbox
    }
    CLAIM_INSPECTION__C {
        Name InspectionNumber_INS
        Warranty_Claim__c Claim
        Inspector__c User
        Inspection_Date__c Date
        Inspection_Result__c Picklist
        Inspection_Notes__c LongText
        Recommended_Repair_Cost__c Currency
    }
    CLAIM_PAYMENT__C {
        Name PaymentNumber_PAY
        Warranty_Claim__c Claim
        Approved_Amount__c Currency
        Payment_Status__c Picklist
        Payment_Date__c Date
        Payment_Reference__c Text
        Payment_Remarks__c LongText
    }
```

| Object | API Name | Purpose |
|---|---|---|
| Warranty | `Warranty__c` | Coverage details, dates, limit, active flag (`WR-{000000}`) |
| Warranty Claim | `Warranty_Claim__c` | Core claim record, eligibility outcome, amounts, status (`CLM-{000000}`) |
| Claim Inspection | `Claim_Inspection__c` | Inspector findings and recommended repair cost (`INS-{000000}`) |
| Claim Payment | `Claim_Payment__c` | Reimbursement tracking and payment reference (`PAY-{000000}`) |
| Warranty Claim Config | `Warranty_Claim_Config__mdt` | Active configurable business thresholds |

**Validation rules**: `End_Date_After_Start_Date` (`Warranty__c`), `Requested_Amount_Positive` and `Rejection_Reason_Required` (`Warranty_Claim__c`), `Payment_Date_When_Processed` (`Claim_Payment__c`).

See [docs/DATA_MODEL.md](docs/DATA_MODEL.md) for full field-level detail.

---

## Project Structure

```text
.
├── AGENTS.md                              # Project rules, workflow, quality gates
├── sfdx-project.json                      # SFDX project (API v68.0), default package dir force-app
├── manifest/package.xml                   # Full metadata manifest
├── config/project-scratch-def.json        # Scratch org definition
├── force-app/main/default/
│   ├── applications/                      # Veloce_Warranty_Management app
│   ├── approvalProcesses/                 # Warranty_Claim_Manager_Approval
│   ├── classes/                           # 8 Apex classes (service, handler, selector, config, controller, tests, factory)
│   ├── customMetadata/                    # Warranty_Claim_Config.Default
│   ├── dashboards/                        # Warranty_Operations_Dashboard
│   ├── flexipages/                        # Claim intake, record page, dashboard page
│   ├── flows/                             # 2 record-triggered flows + 1 screen flow
│   ├── lwc/                               # claimDashboard, claimRegistrationForm,
│   │                                      # claimInspectionInterface, claimStatusTracker
│   ├── objects/                           # 4 custom objects + 1 MDT, fields, validation rules
│   ├── permissionsets/                    # Dealer Employee, Service Inspector, Warranty Manager
│   ├── queues/                            # Veloce_Warranty_Managers
│   ├── reports/                           # Claims by Status, Claims by Dealer, Open Claims Aging
│   ├── roles/                             # 3 persona roles
│   ├── sharingRules/                      # Controlled sharing for custom objects
│   ├── tabs/                              # Custom object and app tabs
│   ├── triggers/                          # WarrantyClaimTrigger, ClaimInspectionTrigger, ClaimPaymentTrigger
│   └── workflows/                         # Warranty_Claim__c workflow metadata
├── docs/                                  # Requirements, plan, data model, security, automation, test plan
└── screenshots/                           # Epic evidence folders (epic-a ... epic-i)
```

---

## Business Rules & Configuration

`Warranty_Claim_Config__mdt` record `Default` (active):

| Setting | Default Value | Effect |
|---|---:|---|
| `Approval_Threshold_Amount__c` | 50,000 | Claims at/above this amount set `Requires_Manager_Approval__c` and enter manager approval |
| `Duplicate_Window_Days__c` | 30 | Open claims with same vehicle + issue category within N days are blocked |
| `Max_Claim_Percent_Of_Coverage__c` | 100 | `Requested_Amount__c` is capped at `Coverage_Limit__c * percent / 100` |

Additional backend-enforced rules in `WarrantyClaimService`:

- Claim date cannot be in the future; requested amount must be greater than zero.
- Warranty must exist and be `Active`, and its vehicle must match the claim vehicle.
- Claim date must fall within `Start_Date__c` and `End_Date__c`.
- Customer and dealer are defaulted from the warranty when blank.
- Rejected claims require `Rejection_Reason__c`.
- `Paid` is allowed only from a valid prior status; `Closed` only from `Paid` or `Rejected`, and only when rejection reason is present or `Total_Paid_Amount__c > 0`.
- Inspection creation updates `Inspection_Count__c` and sets `Inspection Pending` for `Submitted` / `Under Review` claims.
- Processed payment creation/update aggregates `Total_Paid_Amount__c`, sets `Approved_Amount__c` if blank, and transitions the claim to `Paid`.

---

## Backend (Apex)

All custom Apex classes are `with sharing` and use `WITH USER_MODE` for SOQL and `AccessLevel.USER_MODE` / `Security.stripInaccessible` for user-initiated DML; system-calculated rollup updates are explicitly documented with `AccessLevel.SYSTEM_MODE`.

| Class | Role |
|---|---|
| `WarrantyClaimService` | Core eligibility, duplicate detection, status transition, closure, and post-inspection/payment rollup logic |
| `WarrantyClaimTriggerHandler` | Dispatches `before insert` / `before update` from `WarrantyClaimTrigger` |
| `WarrantyClaimSelector` | Bulk SOQL for warranties and recent claims |
| `ClaimConfigService` | Loads active Custom Metadata configuration with fallback defaults |
| `WarrantyClaimController` | `@AuraEnabled` facade for LWC reads and creates |
| `WarrantyClaimTestDataFactory` | Fictional test data builders |
| `WarrantyClaimServiceTest` | Positive, negative, boundary, inspection/payment lifecycle, and 200-record bulk tests |
| `WarrantyClaimControllerTest` | `System.runAs` manager persona tests, permission set / role checks, null-input error assertions |

Triggers: `WarrantyClaimTrigger` (before insert/update), `ClaimInspectionTrigger` (after insert), `ClaimPaymentTrigger` (after insert/update).

---

## Automation

| Metadata | Type | Purpose |
|---|---|---|
| `End_Date_After_Start_Date` | Validation Rule | Warranty end date must not precede start date |
| `Requested_Amount_Positive` | Validation Rule | Claim requested amount must be positive |
| `Rejection_Reason_Required` | Validation Rule | Rejection reason mandatory when status is `Rejected` |
| `Payment_Date_When_Processed` | Validation Rule | Payment date mandatory when payment status is `Processed` |
| `RT_WarrantyClaim_BeforeSave_Defaults` | Record-Triggered Flow (Before Save) | Sets default claim field values when blank |
| `RT_WarrantyClaim_AfterSave_Routing` | Record-Triggered Flow (After Save) | Creates an inspection task when status changes to `Inspection Pending` |
| `SF_Submit_Warranty_Claim` | Screen Flow | Guided claim submission with details, confirmation, and submission error path |
| `Warranty_Claim_Manager_Approval` | Approval Process | Manager approval/rejection for claims meeting approval criteria |

Complex cross-object eligibility, duplicate detection, and bulk-safe validation are implemented in Apex rather than Flow.

---

## Lightning Web Components

| Component | Purpose |
|---|---|
| `claimDashboard` | Displays claim status counts and recent claims from `WarrantyClaimController`, with loading, empty, and error states |
| `claimRegistrationForm` | `lightning-record-edit-form` for claim creation with toast feedback and field reset |
| `claimInspectionInterface` | Loads claims pending inspection, captures inspection date/result/cost/notes, saves via Apex, refreshes wire |
| `claimStatusTracker` | Record-aware status/timeline component |

Components are exposed on the `Veloce_Claim_Intake`, `Veloce_Warranty_Dashboard`, and `Veloce_Claim_Record_Page` FlexiPages inside the `Veloce_Warranty_Management` Lightning app.

---

## Security Model

| Persona | Permission Set / Role | Intended Scope |
|---|---|---|
| System Administrator | Standard Admin | Full configuration and data access |
| Dealer Employee | `Veloce_Dealer_Employee` / `Veloce_Dealer_Employee` | Register context, submit and view own/dealer claims, read inspections/payments |
| Service Inspector | `Veloce_Service_Inspector` / `Veloce_Service_Inspector` | Review assigned claims, record inspections |
| Warranty Manager | `Veloce_Warranty_Manager` / `Veloce_Warranty_Manager` | Approve/reject, oversee payments and reporting |

Additional controls: private OWD with criteria/owner-based sharing rules for all four custom objects, `Veloce_Warranty_Managers` queue, `with sharing` Apex, `USER_MODE` queries/DML, and `System.runAs` tests.

See [docs/SECURITY_MATRIX.md](docs/SECURITY_MATRIX.md) for the object- and field-level access matrix.

---

## Reports & Dashboard

Metadata in `force-app/main/default/reports` and `dashboards`:

- **Claims by Status**
- **Claims by Dealer**
- **Open Claims Aging**
- **Warranty Operations Dashboard** (`VeloceWarrantyDashboards`)

---

## Setup, Deployment & Verification

**Prerequisites**

- Salesforce CLI (`sf`) v2.x (verified: `@salesforce/cli/2.162.7`)
- Authorized Salesforce Developer Edition org (API version `68.0`)
- Node.js (for LWC tooling, optional)

**Authenticate and inspect**

```bash
sf org login web --alias veloce-dev
sf org display --target-org veloce-dev
```

**Deploy source**

```bash
sf project deploy start --source-dir force-app --target-org veloce-dev
```

**Run all Apex tests with coverage**

```bash
sf apex run test --test-level RunLocalTests --code-coverage --result-format human --target-org veloce-dev
```

**Retrieve source (if needed)**

```bash
sf project retrieve start --manifest manifest/package.xml --target-org veloce-dev
```

> Never deploy to production. Use only an authorized Developer Edition / scratch org and fictional data.

---

## Test Results & Coverage

Verified in the connected Developer Edition org (`veloce-dev`), latest completed test run `707g8000018fHxqAAE`:

| Metric | Result |
|---|---:|
| Tests executed | 9 |
| Passed | 9 |
| Failed / Skipped | 0 / 0 |
| Pass rate | 100% |

Coverage for project Apex classes and triggers (`ApexCodeCoverageAggregate`):

| Apex Class / Trigger | Covered | Uncovered | Coverage |
|---|---:|---:|---:|
| `ClaimConfigService` | 14 | 0 | 100% |
| `WarrantyClaimController` | 27 | 0 | 100% |
| `WarrantyClaimSelector` | 9 | 2 | 81.8% |
| `WarrantyClaimService` | 102 | 17 | 85.7% |
| `WarrantyClaimTriggerHandler` | 5 | 0 | 100% |
| `WarrantyClaimTrigger` | 4 | 0 | 100% |
| `ClaimInspectionTrigger` | 2 | 0 | 100% |
| `ClaimPaymentTrigger` | 2 | 0 | 100% |
| **Project total** | **165** | **19** | **89.7%** |

All project classes exceed the 75% per-class gate and the aggregate exceeds the 85% gate.

---

## Documentation

| Document | Contents |
|---|---|
| [docs/PROJECT_REQUIREMENTS.md](docs/PROJECT_REQUIREMENTS.md) | Business context, personas, functional and non-functional requirements, acceptance criteria |
| [docs/IMPLEMENTATION_PLAN.md](docs/IMPLEMENTATION_PLAN.md) | Delivery phases and architecture decisions |
| [docs/DATA_MODEL.md](docs/DATA_MODEL.md) | Objects, fields, relationships, ERD, validation rules |
| [docs/AUTOMATION_INVENTORY.md](docs/AUTOMATION_INVENTORY.md) | Validation rules, flows, Apex automation inventory |
| [docs/SECURITY_MATRIX.md](docs/SECURITY_MATRIX.md) | Personas, object/FLS/record-level access design |
| [docs/TEST_PLAN.md](docs/TEST_PLAN.md) | Test strategy and coverage gates |
| [docs/WORKSPACE_INSPECTION.md](docs/WORKSPACE_INSPECTION.md) | Initial environment inspection |
| [docs/PROJECT_PROGRESS.md](docs/PROJECT_PROGRESS.md) | Phase/epic tracker (planning-era snapshot) |

---

## Current Status & Known Gaps

- Deployed to the authorized Developer Edition org: custom objects/fields, Apex classes/triggers, 3 flows, approval process, 4 LWC bundles, 3 permission sets, roles, queues, and sharing rules.
- Source-only (not yet present in the org as of the last metadata check): the 3 reports and `Warranty_Operations_Dashboard`.
- `screenshots/` contains epic folders but no captured screenshots yet; add real evidence only after org walkthroughs.
- `claimStatusTracker` is a minimal record-aware stub; full timeline visualization is a future enhancement.
- `docs/PROJECT_PROGRESS.md` and `docs/AUTOMATION_INVENTORY.md` are planning-era snapshots and should be synced with the implemented state above.
- All data used for testing is fictional; no real PII, tokens, or credentials are stored in this repository.
