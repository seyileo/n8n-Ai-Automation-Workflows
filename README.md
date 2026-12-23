# n8n-Contract-PDF-LLM-Extraction-Check
Upload a supplier contract PDF through a form. The workflow extracts the text and uses Google Gemini to pull out the key commercial terms: payment days, early-payment discount, volume rebate, auto-renewal notice, and the price schedule. It validates the extracted data and sends anything incomplete to human review. For valid contracts, it compares the terms with your invoice ledger in Google Sheets. It flags overcharges, missed or available discounts, rebate thresholds, and auto-renewal deadlines, then logs the findings to a report sheet.

Setup: Import the JSON into n8n. Add your own Google Gemini and Google Sheets credentials. Then set the placeholder sheet ID and tab names for the invoice ledger and the findings report.

One-line version: An n8n workflow that extracts terms from supplier contract PDFs with Gemini and checks invoices against them for overcharges, missed discounts, rebates and renewal deadlines.
