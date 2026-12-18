# Security Matrix - Warranty Claim Processing System

## 1. Personas
| Persona | Intended Access | Primary Object Access |
|---|---|---|
| System Administrator | Full config/data access | All |
| Dealer Employee | Create/manage own dealer claims and related vehicle/warranty context | Asset(read), Warranty(read), Claim(CRUD limited), Inspection(read), Payment(read) |
| Service Inspector | Inspect assigned claims, record inspection outcomes | Claim(read/update limited), Inspection(CRUD own), Warranty/Asset(read) |
| Warranty Manager | Approve/reject, oversee payments and reporting | Claim(read/update/approve), Inspection(read), Payment(CRUD), reports |

## 2. Object-Level Access (Proposed)
Legend: C=Create, R=Read, U=Update, D=Delete, -=None

| Object | Admin | Dealer Employee | Service Inspector | Warranty Manager |
|---|---:|---:|---:|---:|
| Account (Customer/Dealer) | CRUD | R | R | R |
| Contact | CRUD | R | R | R |
| Product2 | CRUD | R | R | R |
| Asset (Vehicle) | CRUD | R (C/U if allowed by process) | R | R |
| Warranty__c | CRUD | R | R | RU |
| Warranty_Claim__c | CRUD | CRU (no delete) | RU (inspection/status fields limited) | RU (approve/reject/close) |
| Claim_Inspection__c | CRUD | R | CRU | R |
| Claim_Payment__c | CRUD | R | -/R | CRU |
| Warranty_Claim_Config__mdt | CRUD (setup) | R (via apex) | R (via apex) | R (via apex) |
| Reports/Dashboards | Manage | Run/View | Run/View | Manage/Run |

## 3. Field-Level Security (Key Sensitive/Controlled Fields)
| Field | Admin | Dealer Employee | Service Inspector | Warranty Manager |
|---|---:|---:|---:|---:|
| Warranty_Claim__c.Status__c | Edit | Edit (limited via flow/apex) | Edit limited | Edit |
| Warranty_Claim__c.Requested_Amount__c | Edit | Edit on create | Read | Read/Edit |
| Warranty_Claim__c.Approved_Amount__c | Edit | Read | Read | Edit |
| Warranty_Claim__c.Rejection_Reason__c | Edit | Read | Read | Edit |
| Warranty_Claim__c.Eligibility_Notes__c | Edit | Read | Read | Read |
| Claim_Inspection__c.Inspection_Result__c | Edit | Read | Edit | Read |
| Claim_Inspection__c.Recommended_Repair_Cost__c | Edit | Read | Edit | Read |
| Claim_Payment__c.Payment_Status__c | Edit | Read | No Access/Read | Edit |
| Claim_Payment__c.Payment_Reference__c | Edit | Read | No Access | Edit |

*Final FLS will be implemented via permission sets and verified with tests.*

## 4. Record-Level Security (Proposed)
- OWD:
  - Account/Contact/Product2/Asset: Private or Controlled by Parent (to confirm in org)
  - Warranty__c: Private
  - Warranty_Claim__c: Private (or Controlled by Parent if master-detail chosen)
  - Claim_Inspection__c: Controlled by Parent
  - Claim_Payment__c: Controlled by Parent
- Role Hierarchy: `System Admin > Warranty Manager > Service Inspector` and `System Admin > Warranty Manager > Dealer Employee` (or per business visibility needs).
- Sharing Rules:
  - Dealer users share claims by Dealer Account ownership/criteria.
  - Inspectors get access via queue/ownership or criteria-based sharing for assigned claims.
  - Warranty Managers access all claims in region/business unit (criteria-based or role hierarchy).

## 5. Security Enforcement in Code/UI
- Apex classes use `with sharing` by default; selective `without sharing` only when justified and documented.
- SOQL/DML use `WITH USER_MODE` / security checks where appropriate.
- Controllers return safe errors; no sensitive system details.
- LWC actions respect server-side permissions (UI hiding not sufficient).
- Approval/reimbursement actions restricted to manager permission set.

## 6. Verification Plan
- Apex `System.runAs` tests for Dealer/Inspector/Manager profiles or permission-set-assigned users.
- Negative tests: unauthorized edit/approve/payment access.
- Manual org verification (after deployment): login/as-user checks, field visibility, record access. 
