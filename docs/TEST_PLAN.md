# Test Plan - Warranty Claim Processing System

## 1. Scope
Covers Apex unit tests, automation tests, LWC functional checks, security tests, integration/E2E, and deployment verification for Veloce Motors India Warranty Claim Processing System.

## 2. Test Levels

### 2.1 Apex Unit Tests (Phase 4/9)
- Positive: valid claim creation, eligibility pass, inspection pass, approval, payment, closure.
- Negative: missing/expired/inactive warranty, vehicle mismatch, invalid amount, duplicate claim, close without prerequisites, missing rejection reason.
- Boundary: claim date on warranty start/end, amount exactly at limit/threshold, 0/negative amounts.
- Bulk: 200 claims/inspections/payments in one transaction.
- Security: `System.runAs` for Dealer Employee, Service Inspector, Warranty Manager.
- Exception: assert expected exceptions/AuraHandledException messages.

### 2.2 Automation Tests (Phase 5)
- Validation rule fire/pass cases.
- Flow entry criteria and idempotency (no infinite loop/duplicate side effects).
- Approval process submit/approve/reject paths.
- Fault-path handling.

### 2.3 LWC Tests (Phase 6)
- Component renders loading/empty/error/success states.
- Form submits valid data and surfaces server validation errors.
- Dashboard/Status tracker refresh behavior.
- Jest tests if LWC test tooling is configured.

### 2.4 Security Tests (Phase 7)
- Object/field access per persona.
- Record access/sharing behavior.
- Unauthorized actions blocked server-side.

### 2.5 E2E / UAT Scenario
1. Register vehicle (Asset) + warranty.
2. Dealer submits claim.
3. System validates eligibility.
4. Inspector records inspection.
5. Manager approves/rejects.
6. Payment recorded.
7. Claim closed.
8. Reports/dashboard reflect data.

## 3. Test Data Strategy
- Use `WarrantyClaimTestDataFactory` for reusable fictional data.
- No real PII.
- Create Accounts (customer/dealer), Contact, Product2, Asset, Warranty__c, Claims, Inspections, Payments.
- Use Custom Metadata or test setup records for threshold config (metadata deploy required).

## 4. Coverage & Quality Targets
- >=75% coverage per Apex class.
- >=85% overall org/project Apex coverage.
- All tests pass (no ignored failures).
- No artificial coverage (assertions required).

## 5. Commands (to run when sf project exists and org is authenticated)
- `sf project deploy start --source-dir force-app --target-org <alias>`
- `sf apex run test --test-level RunLocalTests --code-coverage --result-format human --wait 30 --target-org <alias>`
- `sf apex get test --test-run-id <id> --code-coverage --result-format human --target-org <alias>`
- Lint/typecheck: TBD based on project tooling (ESLint for LWC if present).

## 6. Evidence to Capture
- CLI test output (pass/fail counts, coverage).
- Deployment output.
- Screenshots of UI/flows/reports/security setup (real only).
- Defects and fixes in `docs/DEFECT_LOG.md`.

## 7. Current Status
- No tests executed. Blocked by missing SFDX project, missing sf CLI, and no authenticated Dev Ed org. 
