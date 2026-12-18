# Project Requirements - Warranty Claim Processing System

## 1. Business Context
- Company (fictional): Veloce Motors India
- Problem: Manual/delayed/error-prone warranty claim handling (duplicates, expired warranty claims, poor visibility, incorrect reimbursements).
- Goal: Salesforce-native system to manage claims end-to-end with controlled workflow, security, and auditability.

## 2. Personas
- System Administrator: full configuration and data access.
- Dealer Employee: registers vehicles/warranties context usage, submits claims, views own/dealer claims, responds to rework.
- Service Inspector: reviews assigned claims, records inspections/evidence/recommendation.
- Warranty Manager: approves/rejects claims above thresholds, oversees reimbursements and reporting.

## 3. Core Workflow (Required)
1. Vehicle Registration (Asset/vehicle context): VIN, registration no, model, customer, purchase date, dealer, warranty linkage.
2. Warranty Registration: warranty no, vehicle, start/end dates, coverage type, limit, status.
3. Claim Submission: claim no, customer, vehicle, warranty, date, issue description/category, requested amount, priority, status.
4. Eligibility Validation (backend-enforced): warranty exists/active, claim in coverage period, vehicle-warranty match, valid amount, required fields present, duplicate check.
5. Inspection: inspection date, inspector, result, defect category, notes, recommended repair cost, evidence.
6. Approval: configurable thresholds; approvals for required claims; rejection reason retained.
7. Reimbursement: approved amount, payment status/reference/date/remarks; no real payment gateway.
8. Closure: only when business conditions satisfied; full history retained.

## 4. Functional Requirements

### 4.1 Data & Validation
- Use standard objects where appropriate: Account, Contact, Product2, Asset.
- Custom objects: Warranty__c, Warranty_Claim__c, Claim_Inspection__c, Claim_Payment__c (+ Custom Metadata for config).
- Auto-number claim/warranty/inspection/payment identifiers.
- Validation rules for dates/amounts/status prerequisites.
- Duplicate/matching rules for claim/vehicle/warranty identifiers as applicable.
- Formula/rollup fields for SLA/age/eligibility indicators and totals.

### 4.2 Eligibility & Business Rules (Backend-Enforced)
- Reject/flag if warranty missing, inactive, expired, or not matching vehicle.
- Reject/flag if claim date outside warranty period.
- Reject/flag if requested amount <= 0 or > coverage limit (configurable rule).
- Prevent duplicate open claim for same vehicle + issue category + close claim date window (configurable).
- Enforce required inspection/approval before reimbursement/closure.
- Closure allowed only for: Rejected (with reason) OR Approved+Paid/Payment-Processed as defined.

### 4.3 Automation
- Record-triggered flows for status updates/field stamping/notifications (minimal).
- Screen flow for guided claim submission (optional UX aid, not sole validation).
- Approval process for manager review based on configurable threshold.
- Fault paths and idempotent design (no recursive loops).

### 4.4 UI (LWC)
- Warranty Claim Dashboard: KPIs/recent claims/quick filters.
- Claim Registration Form: create claim with server-side validation feedback.
- Claim Inspection Interface: inspector records result/recommendation.
- Claim Status Tracker: timeline/status visibility for a claim.

### 4.5 Security
- OWD private for claims/inspections/payments (proposed); controlled sharing.
- Role hierarchy: Admin > Warranty Manager > Service Inspector / Dealer Employee.
- Permission sets per persona; least privilege.
- FLS enforced; no reliance on UI hiding.
- Field history tracking on key claim fields.

### 4.6 Reports & Dashboard
- Claims by status/dealer/category.
- Approved vs rejected.
- Pending inspection.
- Monthly claim trend.
- Reimbursement summary.
- Management dashboard answering operational questions.

### 4.7 Testing & Quality
- Apex unit tests: positive, negative, boundary, bulk (200), System.runAs, exception assertions.
- Coverage target: >=75% per class, >=85% overall (real).
- End-to-end workflow verification in org (once available).

## 5. Non-Functional Requirements
- Bulkified Apex (no SOQL/DML in loops).
- Secure Apex (sharing, CRUD/FLS, USER_MODE where appropriate).
- No hard-coded thresholds; use Custom Metadata Type.
- Idempotent automation; recursion prevention.
- Meaningful errors and flow fault handling.
- No real PII/secrets.

## 6. Constraints / Assumptions (Current)
- Salesforce CLI (`sf`) is not installed in this environment (verified 2026-12-19).
- No Developer Edition org is authenticated/available in workspace.
- Workspace is greenfield (no SFDX project metadata).
- Real deployment/org verification is blocked until CLI + authorized Dev Ed org are available.
- Real screenshots cannot be produced until the app exists in an org.

## 7. Acceptance Criteria (Project-Level)
- Working end-to-end claim lifecycle in Developer Edition org.
- Backend-enforced eligibility/approval/closure rules.
- Secure persona-based access verified by tests/runAs.
- LWCs functional with loading/empty/error states.
- Reports/dashboard show real data.
- Tests pass with required coverage (evidence from CLI).
- Documentation matches actual implementation with real screenshots.
- Clean repo with no secrets. 
