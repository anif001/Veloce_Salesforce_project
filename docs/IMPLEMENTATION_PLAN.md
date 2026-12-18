# Implementation Plan - Warranty Claim Processing System

## 0. Current State (Inspected 2026-12-19)
- Workspace: `C:\Users\shaik\OneDrive\Desktop\Salesforce_Project` contains only `a.txt` (plus planning docs being created now).
- No `sfdx-project.json`, no `force-app/`, no Salesforce metadata.
- Salesforce CLI: `sf` NOT installed (command not found; common paths checked). Node/npm/git present.
- Org auth: cannot verify (no sf). No local auth artifacts in project.
- Git: Desktop-level git repo; project folder currently untracked.

## 1. Delivery Strategy
- Follow required order: Data model -> Backend Apex/tests -> Automation -> LWC -> Security/Analytics -> Final testing -> Deploy/verify -> Docs.
- Build incrementally with deploy/test checkpoints per phase.
- Keep implementation and verification separate in `docs/PROJECT_PROGRESS.md`.

## 2. Phase Plan

### Phase 1 - Inspection (DONE, partially blocked)
- [x] Inspect workspace/files/git.
- [x] Check CLI/tooling.
- [ ] Confirm Salesforce org access (BLOCKED: sf missing).
- Exit: inspection report + plan (this document set). STOP for approval before major implementation.

### Phase 2 - Project Scaffold (Blocked until tooling decision)
- Install/configure Salesforce CLI (`sf`) OR use pre-installed sf if provided.
- Create SFDX project structure (`sf project generate` or manual scaffold).
- Configure `sfdx-project.json`, `.forceignore`, `.gitignore` (Salesforce-specific).
- Authenticate authorized Developer Edition org (`sf org login web`) and set default alias.
- Verify with `sf org display` / `sf project deploy start --dry-run` (when metadata exists).

### Phase 3 - Data Model (Epic A/B foundation)
- Create objects/fields/relationships/record types/tabs.
- Add validation rules, formula fields, rollups, lookup filters.
- Create Custom Metadata Type for thresholds/windows (approval threshold, duplicate window days, max claim % of coverage, etc.).
- Add layouts/lightning record pages/path (minimal needed).
- Deploy and verify in org (Schema Builder, object manager, sample records).

### Phase 4 - Backend Apex (Epic E)
- Classes (planned): 
  - `WarrantyClaimService` (business rules/eligibility/closure checks)
  - `WarrantyClaimTriggerHandler` (+ trigger)
  - `ClaimInspectionService`
  - `ClaimPaymentService`
  - `WarrantyClaimSelector` (SOQL)
  - `ClaimConfigService` (Custom Metadata access/caching)
  - `WarrantyClaimController` (AuraEnabled, thin)
  - `WarrantyClaimTestDataFactory`
  - Test classes per module
- Implement bulkified trigger handler, recursion guard, duplicate/eligibility checks, meaningful exceptions.
- Enforce security in queries/DML (USER_MODE / Security.stripInaccessible where appropriate) and sharing.
- Run Apex tests; fix failures; capture real coverage.

### Phase 5 - Automation (Epic D)
- Validation rules (backend declarative) for key constraints.
- Record-triggered flow(s): status stamping/defaulting/owner queue routing (minimal).
- Screen flow: guided claim intake (calls Apex or validates inputs).
- Approval process: submit claims over threshold to Warranty Manager; capture rejection reason.
- Fault paths and debug logs; test bulk/negative cases.

### Phase 6 - LWC (Epic G)
- `claimDashboard` (Apex-backed metrics/list)
- `claimRegistrationForm` (create claim; shows server validation errors)
- `claimInspectionInterface` (record inspection)
- `claimStatusTracker` (status/timeline)
- Include loading/empty/error states, toast, refresh, responsive layout.
- Jest/LWC tests if tooling available; otherwise functional org testing documented.

### Phase 7 - Security (Epic C)
- Permission sets: `Veloce_Dealer_Employee`, `Veloce_Service_Inspector`, `Veloce_Warranty_Manager`, `Veloce_Admin_Ext` (as needed).
- OWD/sharing rules/roles; FLS; field history tracking.
- System.runAs tests for access; manual verification in org.

### Phase 8 - Reports & Dashboard (Epic H)
- Reports and dashboard folder; charts; management dashboard.
- Validate with seeded data.

### Phase 9 - Final Testing (Epic F + E2E)
- Apex tests (all), bulk 200, negative/boundary, runAs, integration scenario.
- CLI evidence captured to docs.

### Phase 10 - Deployment & Verification
- Deploy to authorized Dev Ed org.
- Verify metadata + functional walkthrough.

### Phase 11 - Documentation & GitHub (Epics I/B evidence)
- Update docs with actual implementation/results.
- Capture real screenshots in `screenshots/epic-*`.
- Prepare README and commit/push only when asked.

## 3. Apex Architecture (Proposed)
- **Trigger**: `WarrantyClaimTrigger` (single trigger) -> `WarrantyClaimTriggerHandler`.
- **Handler**: dispatch before/after insert/update; bulk collections; recursion guard.
- **Service**: `WarrantyClaimService` for eligibility, duplicate detection, status transition validation, closure rules.
- **Selector**: `WarrantyClaimSelector` centralizes SOQL (warranty/vehicle/inspection/payment joins).
- **Config**: `ClaimConfigService` reads `Warranty_Claim_Config__mdt` (thresholds, duplicate window).
- **Controllers**: thin @AuraEnabled methods delegating to services; map exceptions to AuraHandledException.
- **Utility**: validation/error helpers (small, justified).
- **Async (only if justified)**: Queueable for non-critical post-approval notifications/audit; not required for core validation.

## 4. Flow / Approval Design (Proposed)
- **Validation Rules**: required fields, amount > 0, claim date not future, closure/rejection reason constraints.
- **Record-Triggered Flow (before-save)**: set default status on create, stamp derived fields where declarative/simple.
- **Record-Triggered Flow (after-save)**: create follow-up tasks/notifications on status changes (if needed); fault path.
- **Screen Flow**: "Submit Warranty Claim" guided intake for dealer users.
- **Approval Process**: on Warranty_Claim__c when requested amount >= threshold (from config) or manager review flag; approver = Warranty Manager queue/user; approve -> Approved; reject -> Rejected with reason.
- **Apex over Flow**: duplicate detection across records, vehicle-warranty eligibility joins, transaction-safe validations.

## 5. LWC Architecture (Proposed)
- `claimDashboard`: displays metrics (by status/counts), recent claims; calls `WarrantyClaimController.getDashboardData()`.
- `claimRegistrationForm`: lightning-record-edit-form or custom form calling Apex; handles server errors.
- `claimInspectionInterface`: list/selected claim + inspection form; saves via Apex.
- `claimStatusTracker`: shows claim status path/history.
- Shared: LDS/toast/navigation; Apex methods with `@AuraEnabled(cacheable=true)` for reads.

## 6. Risks / Salesforce Limitations
- No sf CLI/org => cannot implement/verify in Salesforce yet (primary blocker).
- Standard Asset/Product2/Account modeling choices depend on org defaults; will confirm before creating record types.
- Approval process metadata deployment can be fiddly; may need manual setup documented with evidence.
- Rollup summaries require master-detail; may use DLRS-like logic is not allowed (no external packages assumed) so prefer master-detail where safe or Apex aggregate.
- Duplicate Rules/Matching Rules have metadata constraints; will test in Dev Ed.
- Desktop git repo scope risk; need careful `.gitignore`/repo root decision before commits.

## 7. Immediate Next Actions (after approval)
1. Install/configure Salesforce CLI `sf` and authenticate Developer Edition org.
2. Scaffold SFDX project in this folder.
3. Start Phase 3 data model metadata creation. 
