# Contract PDF Extraction Check

An n8n workflow that extracts terms from supplier contract PDFs with Gemini and checks invoices against them for overcharges, missed discounts, rebates and renewal deadlines.

**Workflow file:** [contract-pdf-extraction-check.json](contract-pdf-extraction-check.json)

## What it does

Upload a supplier contract PDF through a form. The workflow extracts the text and uses Google Gemini to pull out the key commercial terms: payment days, early-payment discount, volume rebate, auto-renewal notice, and the price schedule.

It validates the extracted data and sends anything incomplete to human review. For valid contracts, it compares the terms with your invoice ledger in Google Sheets. It flags overcharges, missed or available discounts, rebate thresholds, and auto-renewal deadlines, then logs the findings to a report sheet.

## Setup

1. Import the JSON into n8n.
2. Add your own Google Gemini and Google Sheets credentials.
3. Set the placeholder sheet ID and tab names for the invoice ledger and the findings report.

## Known issues and fixes

This issue is present in the workflow file as supplied. The fix is a suggestion and has not been applied.

### 1. The "today" date is fixed

- **Issue:** The "Check Contract Terms" step uses a fixed test date of 5 September 2026 instead of the current date. Discount windows and auto-renewal deadlines are therefore worked out from the wrong day.
- **Fix:** In that step's code, change the `AS_OF` line to `const AS_OF = new Date();`.

[Back to all workflows](../../README.md)
