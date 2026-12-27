# Coupa-Like Mock API

A Postman collection with sample procurement data, for testing the API workflows in this repo without a live system.

**Collection file:** [Coupa-Like_Mock_API.postman_collection.json](Coupa-Like_Mock_API.postman_collection.json)

## How to use it

1. Import the collection into Postman.
2. Create a mock server from the collection. Postman gives you a mock server URL.
   To send requests from Postman itself, set the collection's `mock_url` variable to that URL.
3. In n8n, set each endpoint URL to your mock server URL plus the path below. For example: `https://<your-mock-id>.mock.pstmn.io/api/invoices`.
4. Enter any text for the OAuth client ID and secret. The saved token response is a dummy value.

## Endpoints used by the workflows

| Saved example | Method and path | Used by |
| --- | --- | --- |
| Get Access Token | `POST /oauth2/token` | [3-Way Match via API](../workflows/3-way-match-via-api/), [PO Delta Sync](../workflows/po-delta-sync/) |
| List Purchase Orders | `GET /api/purchase_orders` | [3-Way Match via API](../workflows/3-way-match-via-api/) |
| List Invoices | `GET /api/invoices` | [3-Way Match via API](../workflows/3-way-match-via-api/) |
| List Goods Receipts | `GET /api/goods_receipts` | [3-Way Match via API](../workflows/3-way-match-via-api/) |
| Match Results | `POST /api/match_results` | [3-Way Match via API](../workflows/3-way-match-via-api/) |
| Updated Purchase Orders | `GET /api/purchase_orders/updated` | [PO Delta Sync](../workflows/po-delta-sync/) |

The collection also has examples for creating a purchase order, the most recent purchase order, current supplier items and contracts. The workflows in this repo don't use these yet.

[Back to all workflows](../README.md)
