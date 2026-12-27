# 3-Way Match via API

An n8n workflow that pulls POs, invoices and goods receipts from an API, runs a 3-way match, and logs matches and exceptions to Google Sheets.

**Workflow file:** [3-way-match-via-api.json](3-way-match-via-api.json)

## What it does

Automates a procurement 3-way match. The workflow authenticates with an OAuth2 client-credentials token. It then fetches purchase orders, invoices and goods receipts from an API and merges them by PO number.

It flags exceptions where quantities, prices (within a tolerance), suppliers or goods condition don't match. It also logs the results to Google Sheets, with a PO-level status and notes for each discrepancy.

## Setup

1. Import the JSON into n8n.
2. Set your API endpoint URLs and OAuth client ID and secret.
3. Add your own Google Sheets credential.
4. Set the sheet ID and tab names.

[Back to all workflows](../../README.md)
