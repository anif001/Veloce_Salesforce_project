# AGENTS.md - Warranty Claim Processing System

## Project
- Title: Customer Warranty Claim Processing System
- Company (fictional): Veloce Motors India
- Platform: Salesforce CRM (Developer Edition)
- Workspace: `C:\Users\shaik\OneDrive\Desktop\Salesforce_Project`

## Role
Act as Senior Salesforce Solution Architect/Developer/QA/DevOps/Tech Writer. Deliver a working, secure, testable Salesforce application. Prioritize correctness, security, maintainability, and verified deployment over speed.

## Non-Negotiable Rules
- Inspect before modifying. Never overwrite blindly.
- Do not assume API names exist; verify in metadata/org.
- Never invent test results, coverage, deployment success, or screenshots.
- Backend/data model first; then automation; then LWC; then security/analytics.
- Apex must be bulkified (no SOQL/DML in loops), secure (CRUD/FLS/sharing), and handle errors meaningfully.
- No hard-coded business thresholds; use Custom Metadata Type for configurable values.
- Prevent duplicate/recursive processing; design idempotent automation.
- Do not expose secrets/tokens. No real PII; use fictional data only.
- Do not deploy to production. Ask before destructive/org-wide/irreversible actions.
- Commit only when explicitly asked. Check `git status` before committing; never commit credentials.
- Keep implementation vs. verification separate in tracking.

## Required Workflow
1. Inspection (workspace, CLI, org, metadata, git)
2. Requirement analysis & planning docs (`docs/`)
3. Data model (objects/fields/relationships/validation/formulas/tabs) -> deploy & verify
4. Backend Apex + tests -> deploy & run tests
5. Declarative automation (flows/approvals) -> debug & test
6. LWC -> connect to verified Apex -> test UX
7. Security (profiles/perm sets/OWD/roles/sharing/FLS) -> verify with tests
8. Reports & dashboards -> verify data
9. Final end-to-end/bulk/negative/security testing
10. Deploy to authorized Developer Edition org -> verify
11. Documentation with real screenshots/results
12. GitHub prep (clean, no secrets)

## Architecture
- Data: standard objects (Account, Contact, Product2, Asset) + custom (Warranty__c, Warranty_Claim__c, Claim_Inspection__c, Claim_Payment__c)
- Logic: Apex service/handler/selector/utility classes; thin controllers
- Automation: record-triggered/screen flows, approval process, minimal & justified
- UI: LWCs (Dashboard, Registration Form, Inspection Interface, Status Tracker)
- Security: Admin, Dealer Employee, Service Inspector, Warranty Manager personas

## Quality Gates
- Every Apex class >= 75% coverage; overall >= 85% (real tests, no gaming)
- Bulk tests (200 records), negative/boundary, System.runAs, exception assertions
- Lint/typecheck/test commands run when available; document commands in this file when confirmed

## Documentation
Maintain `docs/` and `screenshots/` per project spec. Keep docs synced to actual implementation. Record real screenshot evidence only.

## Commands (confirmed)
- Git: `git -C <repo> status/diff/log`
- Salesforce CLI: NOT INSTALLED in current environment (verified 2026-12-19). Install/configure `sf` before deploy/test steps.
- Build/Test/Lint: TBD once SFDX project and tooling are created.

## Current Status (2026-12-19)
- Workspace inspected: contains only `a.txt` (requirements). No SFDX project, no source, no sf CLI, no org auth.
- Planning started. No implementation/deployment performed.
