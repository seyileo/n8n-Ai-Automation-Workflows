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

[Back to all workflows](../../README.md)
