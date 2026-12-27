# PO Delta Sync

An n8n workflow that fetches only the purchase orders changed since the last run, logs them to Google Sheets and updates a sync checkpoint.

**Workflow file:** [po-delta-sync.json](po-delta-sync.json)

## What it does

An incremental sync for purchase orders. The workflow authenticates with an OAuth2 client-credentials token. It reads the last sync timestamp from a Google Sheets state tab, then fetches only the purchase orders updated since then, newest first.

It logs each change (PO number, status, total, supplier, timestamps) to a change-log tab. It then advances the sync checkpoint, so the next run only picks up new changes. On the first run, with no checkpoint, it syncs everything.

## Setup

1. Import the JSON into n8n.
2. Set your API endpoint URLs and OAuth client ID and secret.
3. Add your own Google Sheets credential.
4. Set the sheet ID and the tab names. The sheet needs a sync-state tab with `sync_key` and `last_checked_at` columns, plus a change-log tab.
5. Before the first run, add one row to the sync-state tab with `sync_key` set to `purchase_orders_updated` and `last_checked_at` left blank.

## Test it with the mock API

The [Coupa-Like Mock API](../../postman/) Postman collection has sample data for this workflow. Create a mock server from it, then use these paths after your mock server URL:

| Workflow step | Path |
| --- | --- |
| Get Access Token | `/oauth2/token` |
| Get Updated Purchase Orders | `/api/purchase_orders/updated` |

With the sample data, expect 3 changes to be logged: PO-1003, PO-1007 and PO-1012. The mock always returns the same saved response, so it ignores the date filter and sort order, and every run logs the same 3 changes again.

## Known issues and fixes

These issues are present in the workflow file as supplied. The fixes are suggestions and have not been applied.

### 1. Changes can be lost if a run fails

- **Issue:** "Update Sync State" is set to run before the purchase orders are fetched, not after they are logged. If the fetch or the logging then fails, the checkpoint has already moved on and the next run skips those changes.
- **Fix:** Disconnect "Update Sync State" from "Determine Sync Window" and connect it after "Log PO Changes". Set it to execute once, and change `.item` to `.first()` in its `last_checked_at` expression.

### 2. A purchase order with no supplier stops the run

- **Issue:** "Format Change Log Entries" fails if any purchase order has a blank supplier, so nothing from that run is logged.
- **Fix:** In that step's code, change `po.supplier.name` to `po.supplier?.name || ''`.

### 3. Large syncs may be incomplete

- **Issue:** "Get Updated Purchase Orders" requests a single page of results. If the API splits long lists into pages, the remaining purchase orders are missed.
- **Fix:** Turn on the **Pagination** option in that step and set it up to match how your API handles pages.

[Back to all workflows](../../README.md)
