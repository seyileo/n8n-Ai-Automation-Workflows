# n8n AI Automation Workflows

A collection of n8n workflows for procurement and finance automation. Each one has its own folder with a description, setup notes and a JSON file you can import.

All workflows are sanitised: credentials, endpoint URLs and sheet IDs have been replaced with placeholders.

## Workflows

| Workflow | What it does | Connects to |
| --- | --- | --- |
| [Contract PDF Extraction Check](workflows/contract-pdf-extraction-check/) | Extracts terms from supplier contract PDFs with Gemini and checks invoices against them for overcharges, missed discounts, rebates and renewal deadlines. | Google Gemini, Google Sheets |
| [3-Way Match via API](workflows/3-way-match-via-api/) | Pulls POs, invoices and goods receipts from an API, runs a 3-way match, and logs matches and exceptions to Google Sheets. | REST API (OAuth2), Google Sheets |
| [PO Delta Sync](workflows/po-delta-sync/) | Fetches only the purchase orders changed since the last run, logs them to Google Sheets and updates a sync checkpoint. | REST API (OAuth2), Google Sheets |

## Test data

The [Coupa-Like Mock API](postman/) Postman collection provides sample data for the 3-Way Match via API and PO Delta Sync workflows, so you can try them without a live system.

## How to use a workflow

1. Open the workflow's folder and download its `.json` file.
2. In n8n, create a new workflow and choose **Import from File** from the menu.
3. Replace every value that starts with `<__PLACEHOLDER_VALUE__` and add your own credentials, following the setup notes in that folder.
4. Run it on test data before using it with live records.
