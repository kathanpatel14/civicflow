# CivicFlow — Digital Public Administration Automation

A low-code portfolio project demonstrating how a simplified housing assistance application can be collected, validated, routed and recorded automatically. Inspired by German public administration (Wohngeld), this is a fictional prototype, not an official service or eligibility assessment.

## What it does

- Collects applications through a dynamic Tally form with conditional questions and document uploads.
- Receives form submissions via an n8n HTTP POST webhook.
- Normalizes 15 form fields, including decoding dropdown option IDs into readable employment statuses.
- Applies eight data-validation checks and seven document-completeness checks.
- Routes applications to one of three processing statuses and generates a reference ID and timestamp.
- Stores ten structured fields in a single n8n Data Table, using explicit column mappings to exclude file-upload arrays.

## Workflow architecture

```mermaid
flowchart TD
    A[Tally form] --> B[Webhook]
    B --> C[Normalize data]
    C --> D{Validate data}
    D -->|Valid| E{Check documents}
    D -->|Invalid| F[Invalid Data]
    E -->|Complete| G[Ready for Review]
    E -->|Incomplete| H[Missing Documents]
    F --> I[Insert database row]
    G --> I
    H --> I
```

## Technology stack

Tally · n8n · Webhooks · HTTP POST · JSON · JavaScript expressions · n8n Data Tables

## Getting started

1. Import `workflow.json` into n8n.
2. Create a Data Table named **CivicFlow Applications** with the columns listed below.
3. Open **Insert row**, select your new table, and confirm the manual column mappings.
4. Create a Tally form with the 15 fields below in the same order. The workflow uses array positions for most fields and the exact label `Employment status` for the dropdown. Set up conditional display rules.
5. Connect the Tally webhook to the n8n test URL and submit fictional data. When ready to run continuously, publish/activate the workflow and switch Tally to the production webhook URL.
6. Follow [TESTING.md](TESTING.md) to check the three routes.

### Form fields (in order)

| Field | Type |
|---|---|
| Full name | Text |
| Email address | Email |
| Postal code | Text |
| Household size | Number |
| Number of children | Number |
| Employment status | Dropdown |
| Monthly household income | Number |
| Monthly rent | Number |
| Rental agreement | File upload |
| Proof of income | File upload |
| Proof of rent payments | File upload |
| Children's birth certificates | File upload |
| Employment contract | File upload |
| Unemployment benefit statement | File upload |
| Pension statement | File upload |

Employment options: Employed, Self-employed, Unemployed, Retired, Student. Show the appropriate additional document field for children, employed, unemployed or retired applicants. Use dummy PDFs only.

### Data Table schema

| Column | Type |
|---|---|
| application_id | String |
| full_name | String |
| email | String |
| postal_code | String |
| household_size | Number |
| employment_status | String |
| monthly_income | Number |
| monthly_rent | Number |
| status | String |
| submitted_at | Date |

## Business rules and limitations

Data validation checks nonempty name and email, a five-digit postal code, household size of at least one, a nonnegative number of children smaller than household size, monthly income above €1,300, and rent above €100. The latter two are arbitrary demonstration thresholds from the exported workflow, **not** official Wohngeld criteria. Document checks verify presence, not authenticity. “Ready for Review” means the case is complete under these demo rules, not approved for benefits.

The application ID uses the execution ID; duplicate submissions are not deduplicated. The current workflow does not send email notifications, call a separate administrative API, or retain uploaded files in the Data Table. Index-based mapping requires the form order to remain consistent. For production, add webhook authentication, robust null and input handling, idempotency, access controls and appropriate retention policies.

## Privacy

The shared workflow is inactive by default. Instance, project and table identifiers were removed, and the table must be selected after import. No execution history, applicant records or uploaded documents are included. Use only synthetic test data.

## Project files

- `workflow.json` — sanitized eight-node workflow export.
- `TESTING.md` — reproducible manual acceptance tests.

