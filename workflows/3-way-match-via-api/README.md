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

## Test it with the mock API

The [Coupa-Like Mock API](../../postman/) Postman collection has sample data for this workflow. Create a mock server from it, then use these paths after your mock server URL:

| Workflow step | Path |
| --- | --- |
| Get Access Token | `/oauth2/token` |
| List Purchase Orders | `/api/purchase_orders` |
| List Invoices | `/api/invoices` |
| List Goods Receipts | `/api/goods_receipts` |
| Match Results Summary | `/api/match_results` |

With the sample data, expect 10 purchase orders: 3 matched (PO-1001, PO-1005 and PO-1009) and 7 exceptions.

## Known issues and fixes

These issues are present in the workflow file as supplied. The fixes are suggestions and have not been applied.

### 1. Duplicate invoices pass as "Matched"

- **Issue:** "Compare 3-Way Match" only checks the first invoice it finds for each PO, so a PO that has been billed twice looks fine.
- **Fix:** Collect every invoice for the PO (use `filter` instead of `find`), compare the total invoiced quantity with the PO quantity, and check the price and supplier on each invoice.

### 2. Missing invoice prices pass as "Matched"

- **Issue:** When an invoice has no unit price, the price comparison never fails, so no exception is raised.
- **Fix:** Before comparing, check that the price is present and is a number. Flag an exception if it isn't.

### 3. Split deliveries are flagged as exceptions

- **Issue:** Only the first goods receipt for each PO is checked. Receipts of 4 and 6 against an order of 10 are reported as a quantity mismatch.
- **Fix:** Add up the quantity received across all receipts for the PO before comparing, and check the condition on each receipt.

### 4. The summary steps never run

- **Issue:** "Match Results Summary" and "Append row in sheet1" are not connected to the rest of the workflow. "Match Results Summary" also has no request body set up.
- **Fix:** Connect "Append row in sheet" to "Match Results Summary", set that step to execute once, and send the total, matched and exception counts in its body. Add an authorisation header if the endpoint needs one.

### 5. The goods receipts request sends no access token

- **Issue:** Unlike the purchase order and invoice requests, "List Goods Receipts" has no `Authorization` header. It will fail if the endpoint requires a login.
- **Fix:** Add the same `Authorization` and `Accept` headers that "List Invoices" uses.

[Back to all workflows](../../README.md)
