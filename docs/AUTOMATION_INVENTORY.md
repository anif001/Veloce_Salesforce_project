# Automation Inventory - Warranty Claim Processing System

Status: Planned (no Salesforce automation implemented yet; no org/CLI available)

## 1. Planned Declarative Automation

| Name (Planned) | Type | Object | Trigger/Entry | Purpose | Fault/Idempotency Notes | Status |
|---|---|---|---|---|---|---|
| VR_Warranty_EndDate_After_StartDate | Validation Rule | Warranty__c | Save | Ensure end date >= start date | N/A | Not Started |
| VR_Claim_RequestedAmount_Positive | Validation Rule | Warranty_Claim__c | Save | Requested amount > 0 | N/A | Not Started |
| VR_Claim_RejectionReason_Required | Validation Rule | Warranty_Claim__c | Save | Require rejection reason when Rejected | N/A | Not Started |
| VR_Payment_Date_When_Processed | Validation Rule | Claim_Payment__c | Save | Payment date required when processed | N/A | Not Started |
| RT_WarrantyClaim_BeforeSave_Defaults | Record-Triggered Flow (Before Save) | Warranty_Claim__c | Create/Update | Set defaults (status, eligibility pending) only when blank | Guard conditions to avoid loops | Not Started |
| RT_WarrantyClaim_AfterSave_Routing | Record-Triggered Flow (After Save) | Warranty_Claim__c | Status change | Queue/task/notification routing | Entry on change only; fault path | Not Started |
| SF_Submit_Warranty_Claim | Screen Flow | Warranty_Claim__c | User action | Guided dealer claim submission | Shows friendly faults; backend still validates | Not Started |
| APR_WarrantyClaim_ManagerApproval | Approval Process | Warranty_Claim__c | Submit for approval | Manager approval for threshold/high-risk claims | Rejection reason required; lock policy defined later | Not Started |

## 2. Planned Apex Automation (for complex logic)

| Name (Planned) | Type | Purpose | Why Apex (not Flow) |
|---|---|---|---|
| WarrantyClaimTrigger / Handler | Apex Trigger | Orchestrate claim lifecycle validations | Complex cross-object checks, duplicate detection, bulk control |
| WarrantyClaimService.validateEligibility | Apex Service | Warranty/vehicle/date/amount eligibility | Requires joins + configurable rules + transaction consistency |
| WarrantyClaimService.detectDuplicates | Apex Service | Duplicate open claim detection | Multi-record query logic and configurable window |
| ClaimInspectionService | Apex Service | Inspection result impacts claim status | Cross-object updates with validation |
| ClaimPaymentService | Apex Service | Payment/closure gating | Enforces closure prerequisites |

## 3. Flow vs Apex Decision Log (Initial)
- Use **Validation Rules** for simple field constraints (fast, declarative, easy to test).
- Use **Flow** for light routing/defaulting/UI guidance and low-complexity automation.
- Use **Apex** for eligibility joins, duplicate detection, bulk-safe multi-record logic, recursion control, and consistent backend enforcement.
- Avoid multiple record-triggered flows per object where one clear flow or Apex handler is cleaner.

## 4. Verification Checklist (when implemented)
- Each automation has entry criteria documented.
- Bulk test with 200 records.
- Negative/fault-path test.
- No recursion/unintended repeated updates.
- Evidence captured in `docs/TEST_RESULTS.md` and screenshots. 
