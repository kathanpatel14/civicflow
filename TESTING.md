# Manual acceptance tests

These are proposed test cases for a fictional application. They are not a claim that every test has been executed. Use your own Tally form and n8n instance, and dummy PDFs.

## Baseline

Use a fictional name and email (e.g. Alex Example, alex@example.com), postal code 10115, household size 2, zero children, employment status Employed, monthly income 2000, and monthly rent 600. Upload dummy PDFs for the rental agreement, proof of income, proof of rent payments, and employment contract.

| Test | Change from baseline | Expected result |
|---|---|---|
| Complete application | None | Ready for Review |
| Missing mandatory document | Omit rental agreement | Missing Documents. |
| Missing conditional document | Omit employment contract | Missing Documents. |
| Child-related document | Set children to 1; omit birth certificate | Missing Documents. |
| Invalid postal code | Use 1234 | Invalid Data |
| Inconsistent household | Set children to 2 | Invalid Data |
| Income demo threshold | Set monthly income to 1300 | Invalid Data |
| Rent demo threshold | Set monthly rent to 100 | Invalid Data |

If Tally prevents a test submission, temporarily use a test form or a synthetic webhook payload matching the form schema rather than removing safeguards from a live form.

## Verify each execution

- The normalized employment status is text, not an array of option IDs.
- Exactly one status branch executes.
- The Insert row node creates one database record with a CF-prefixed application ID and a timestamp.
- The ten mapped columns are populated as expected.
- No document arrays are passed into the Data Table.

A failed normalization or insertion is a failed test; inspect the node error before retrying. If absent uploads arrive as null instead of empty arrays and the document check errors, normalize the absent values to empty arrays before rerunning.
