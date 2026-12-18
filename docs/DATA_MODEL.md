# Data Model - Warranty Claim Processing System

## 1. Design Principles
- Reuse standard objects where they fit (Account, Contact, Product2, Asset).
- Use custom objects for warranty/claim/inspection/payment business records.
- Enforce key integrity with lookups/master-details chosen per ownership/lifecycle needs.
- No hard-coded thresholds: use Custom Metadata Type for configurable rules.

## 2. Object Model (Proposed)

### Standard Objects
| Object | Use | Notes |
|---|---|---|
| Account | Customer Account and Dealer Account | Record Types: `Customer_Account`, `Dealer_Account` (proposed) |
| Contact | Customer contact person | Related to customer Account |
| Product2 | Vehicle Model | Model/catalog info |
| Asset | Registered Vehicle (purchased unit) | Represents VIN-specific vehicle; links customer, dealer, product |

### Custom Objects
| Label | API Name | Purpose | Record Name |
|---|---|---|---|
| Warranty | `Warranty__c` | Warranty coverage for a vehicle | Auto Number `WR-{000000}` |
| Warranty Claim | `Warranty_Claim__c` | Claim submitted against warranty/vehicle | Auto Number `CLM-{000000}` |
| Claim Inspection | `Claim_Inspection__c` | Inspection record for claim | Auto Number `INS-{000000}` |
| Claim Payment | `Claim_Payment__c` | Reimbursement/payment tracking | Auto Number `PAY-{000000}` |
| Warranty Claim Config | `Warranty_Claim_Config__mdt` | Configurable thresholds/rules | Text/DeveloperName |

## 3. Relationships (Proposed)
- Account (Customer) 1---* Asset
- Account (Dealer) 1---* Asset
- Contact *---1 Account (standard)
- Product2 1---* Asset (standard)
- Asset 1---* Warranty__c (Lookup; warranty may be managed separately)
- Warranty__c 1---* Warranty_Claim__c (Master-Detail proposed so claim cannot exist without warranty; enables rollups)
- Asset 1---* Warranty_Claim__c (Lookup, required) for direct vehicle reporting
- Account (Customer) 1---* Warranty_Claim__c (Lookup) for reporting
- Warranty_Claim__c 1---* Claim_Inspection__c (Master-Detail)
- Warranty_Claim__c 1---* Claim_Payment__c (Master-Detail)
- User (Inspector) 1---* Claim_Inspection__c (Lookup to User)

## 4. ERD (Mermaid)
```mermaid
erDiagram
    ACCOUNT ||--o{ CONTACT : has
    ACCOUNT ||--o{ ASSET : customer_owns
    ACCOUNT ||--o{ ASSET : dealer_sells
    PRODUCT2 ||--o{ ASSET : model_of
    ASSET ||--o{ WARRANTY__C : covered_by
    WARRANTY__C ||--o{ WARRANTY_CLAIM__C : has
    ASSET ||--o{ WARRANTY_CLAIM__C : for_vehicle
    ACCOUNT ||--o{ WARRANTY_CLAIM__C : submitted_by
    WARRANTY_CLAIM__C ||--o{ CLAIM_INSPECTION__C : inspected_by_record
    WARRANTY_CLAIM__C ||--o{ CLAIM_PAYMENT__C : paid_by
    USER ||--o{ CLAIM_INSPECTION__C : inspector

    ACCOUNT {
        Id Id
        Name Name
        RecordType DeveloperName
    }
    CONTACT {
        Id Id
        AccountId AccountId
    }
    PRODUCT2 {
        Id Id
        Name ModelName
    }
    ASSET {
        Id Id
        Name VehicleName
        AccountId Customer
        Product2Id VehicleModel
        SerialNumber VIN
    }
    WARRANTY__C {
        Id Id
        Name WarrantyNumber
        Asset__c Vehicle
        Start_Date__c Date
        End_Date__c Date
        Status__c Picklist
        Coverage_Limit__c Currency
    }
    WARRANTY_CLAIM__C {
        Id Id
        Name ClaimNumber
        Warranty__c Warranty
        Vehicle__c Asset
        Customer__c Account
        Claim_Date__c Date
        Requested_Amount__c Currency
        Status__c Picklist
    }
    CLAIM_INSPECTION__C {
        Id Id
        Name InspectionNumber
        Warranty_Claim__c Claim
        Inspector__c User
        Inspection_Result__c Picklist
        Recommended_Repair_Cost__c Currency
    }
    CLAIM_PAYMENT__C {
        Id Id
        Name PaymentNumber
        Warranty_Claim__c Claim
        Approved_Amount__c Currency
        Payment_Status__c Picklist
    }
```

## 5. Key Fields (Proposed)

### Asset (standard, key fields used)
- `Name` (Vehicle label)
- `SerialNumber` (VIN, unique where possible)
- `Vehicle_Registration_Number__c` (Text, optional custom) or map to existing field after org inspection
- `AccountId` (Customer)
- `Dealer_Account__c` (Lookup Account, Dealer record type)
- `Product2Id` (Vehicle Model)
- `PurchaseDate`
- `Status`

### Warranty__c
| Field | API | Type | Req | Notes |
|---|---|---|---|---|
| Warranty Number | Name | Auto Number | Yes | WR-{000000} |
| Vehicle | Vehicle__c | Lookup(Asset) | Yes | Covered vehicle |
| Customer | Customer__c | Lookup(Account) | Yes | Denormalized for access/reporting |
| Dealer | Dealer__c | Lookup(Account) | No | Selling dealer |
| Start Date | Start_Date__c | Date | Yes | |
| End Date | End_Date__c | Date | Yes | Must be >= start |
| Coverage Type | Coverage_Type__c | Picklist | Yes | Standard/Extended/Powertrain/etc. |
| Coverage Limit | Coverage_Limit__c | Currency | Yes | > 0 |
| Status | Status__c | Picklist | Yes | Active/Expired/Voided |
| Warranty Active | Is_Active__c | Formula (Checkbox) | No | Status=Active & within dates |

### Warranty_Claim__c
| Field | API | Type | Req | Notes |
|---|---|---|---|---|
| Claim Number | Name | Auto Number | Yes | CLM-{000000} |
| Warranty | Warranty__c | Master-Detail(Warranty__c) | Yes | Parent |
| Vehicle | Vehicle__c | Lookup(Asset) | Yes | Must match warranty vehicle |
| Customer | Customer__c | Lookup(Account) | Yes | |
| Dealer | Dealer__c | Lookup(Account) | No | |
| Claim Date | Claim_Date__c | Date | Yes | <= TODAY |
| Issue Description | Issue_Description__c | Long Text | Yes | |
| Issue Category | Issue_Category__c | Picklist | Yes | Engine/Electrical/Brakes/Transmission/Body/Other |
| Requested Amount | Requested_Amount__c | Currency | Yes | > 0 |
| Approved Amount | Approved_Amount__c | Currency | No | Set on approval/payment |
| Claim Priority | Claim_Priority__c | Picklist | Yes | Low/Medium/High/Critical |
| Status | Status__c | Picklist | Yes | Draft/Submitted/Under Review/Inspection Pending/Approved/Rejected/Paid/Closed |
| Rejection Reason | Rejection_Reason__c | Long Text | No | Required when Rejected |
| Eligibility Status | Eligibility_Status__c | Picklist | No | Pending/Eligible/Not Eligible |
| Eligibility Notes | Eligibility_Notes__c | Long Text | No | System-populated reason |
| Is Duplicate Suspected | Is_Duplicate_Suspected__c | Checkbox | No | Set by Apex/flow |
| Inspection Count | Inspection_Count__c | Roll-Up Summary | No | COUNT(Claim_Inspection__c) |
| Total Paid Amount | Total_Paid_Amount__c | Roll-Up Summary | No | SUM(Claim_Payment__c.Approved_Amount__c) |

### Claim_Inspection__c
| Field | API | Type | Req | Notes |
|---|---|---|---|---|
| Inspection Number | Name | Auto Number | Yes | INS-{000000} |
| Claim | Warranty_Claim__c | Master-Detail(Warranty_Claim__c) | Yes | |
| Inspection Date | Inspection_Date__c | Date | Yes | |
| Inspector | Inspector__c | Lookup(User) | Yes | |
| Inspection Result | Inspection_Result__c | Picklist | Yes | Pass/Fail/Needs Review |
| Defect Category | Defect_Category__c | Picklist | Yes | |
| Inspection Notes | Inspection_Notes__c | Long Text | No | |
| Recommended Repair Cost | Recommended_Repair_Cost__c | Currency | No | >= 0 |
| Evidence Attached | Evidence_Attached__c | Checkbox | No | |

### Claim_Payment__c
| Field | API | Type | Req | Notes |
|---|---|---|---|---|
| Payment Number | Name | Auto Number | Yes | PAY-{000000} |
| Claim | Warranty_Claim__c | Master-Detail(Warranty_Claim__c) | Yes | |
| Approved Amount | Approved_Amount__c | Currency | Yes | > 0 |
| Payment Status | Payment_Status__c | Picklist | Yes | Pending/Processed/Failed/Cancelled |
| Payment Reference | Payment_Reference__c | Text | No | External ref placeholder |
| Payment Date | Payment_Date__c | Date | No | Required when Processed |
| Payment Remarks | Payment_Remarks__c | Long Text | No | |

### Warranty_Claim_Config__mdt
| Field | API | Type | Notes |
|---|---|---|---|
| Approval Threshold Amount | Approval_Threshold_Amount__c | Currency | Manager approval required at/above |
| Duplicate Window Days | Duplicate_Window_Days__c | Number | Duplicate detection window |
| Max Claim Percent Of Coverage | Max_Claim_Percent_Of_Coverage__c | Percent/Number | Requested amount cap rule |
| Active | Is_Active__c | Checkbox | Select active config |

## 6. Validation Rules (Planned)
- Warranty__c: End Date >= Start Date; Coverage Limit > 0.
- Warranty_Claim__c: Requested Amount > 0; Claim Date <= TODAY; Rejection Reason required when Status=Rejected; cannot Close unless valid state; Vehicle must be populated.
- Claim_Payment__c: Approved Amount > 0; Payment Date required when Processed.

## 7. Rollups / Formulas (Planned)
- Warranty__c.Is_Active__c formula.
- Warranty_Claim__c.Inspection_Count__c rollup count.
- Warranty_Claim__c.Total_Paid_Amount__c rollup sum.
- Warranty_Claim__c.Claim_Age_Days__c formula.
- Optional: Warranty__c.Open_Claims_Count__c rollup.

## 8. Notes / Decisions to Confirm During Implementation
- Master-detail vs lookup for Warranty__c -> Asset and Claim -> Warranty will be finalized when implementing sharing/ownership constraints in Dev Ed.
- Dealer on Asset may be represented by a custom lookup to Account (Dealer record type) to avoid conflicting with standard Asset.AccountId meaning.
- Duplicate rule strategy will combine declarative matching rule (where feasible) + Apex enforcement for complex conditions. 
