# Demo 8: Lead Intake Form to Qualify, Email, and CRM Row

This repository contains an importable n8n workflow that receives a lead form submission, scores the lead automatically, sends the owner a formatted email, and appends the lead to a Google Sheet as a CRM row.

## Files

- `workflow.json` - n8n workflow export
- `sample_payload.json` - high-priority and low-priority test payloads
- `README.md` - setup and testing instructions

## Workflow

1. **Webhook** receives a POST request at `/webhook/lead-intake`.
2. **Score Lead** calculates a 1-10 lead score and assigns `high`, `medium`, or `low` priority.
3. **IF High Priority** routes high-priority leads to a standout email path and all other leads to a standard email path.
4. **Send Email** sends the owner a formatted HTML email with lead details, score, and priority.
5. **Google Sheets** appends a CRM row to the `Leads` sheet.

## Scoring Rules

The workflow starts each lead at `1` point.

- Budget over `$500` adds `3` points.
- Budget over `$2000` adds `5` points instead of the `$500` bonus.
- `project_type` equal to `automation` or `scraping` adds `2` points.
- Message length over `100` characters adds `1` point.
- Final score is capped between `1` and `10`.

Priority labels:

- `high` for score `8` or higher
- `medium` for score `5` to `7`
- `low` for score below `5`

## Lead Form Fields

Send these fields in the webhook JSON body:

```json
{
  "name": "Lead Name",
  "email": "lead@example.com",
  "company": "Example Company",
  "budget": 2500,
  "project_type": "automation",
  "message": "Lead message"
}
```

## Google Sheet Setup

Create a Google Sheet with a tab named `Leads`.

Add this header row:

```text
name,email,company,budget,project_type,message,score,priority,received_at
```

## Required Credentials

Connect these credentials after importing the workflow into n8n:

- **SMTP account** for both Send Email nodes, or replace those nodes with Gmail nodes if your n8n setup uses Gmail OAuth.
- **Google Sheets OAuth2** for the Google Sheets node.

The workflow includes placeholder credential names. After import, open each credential-backed node and select your real credential.

## Import Into n8n

1. Open n8n.
2. Go to **Workflows**.
3. Choose **Import from File**.
4. Select `workflow.json`.
5. Open both **Send Email** nodes.
6. Select your SMTP credential.
7. Replace `owner@example.com` in `fromEmail` and `toEmail` with the real owner email addresses.
8. Open the **Google Sheets** node.
9. Select your Google Sheets OAuth2 credential.
10. Replace `PASTE_GOOGLE_SHEET_ID_HERE` with your spreadsheet ID.
11. Confirm the sheet/tab name is `Leads`.
12. Save and activate the workflow.

## Test With curl

For a saved and active workflow, use the production webhook URL:

```bash
curl -X POST "https://YOUR_N8N_DOMAIN/webhook/lead-intake" \
  -H "Content-Type: application/json" \
  --data '{
    "name": "Aylin Mammadova",
    "email": "aylin.mammadova@example.com",
    "company": "Caspian Growth Studio",
    "budget": 3500,
    "project_type": "automation",
    "message": "We need an automation system that captures inbound leads from our website, enriches company details, routes qualified prospects to the right owner, and logs everything into our CRM without manual copy-paste."
  }'
```

For manual testing inside the n8n editor, click **Listen for test event** on the Webhook node, then use the test webhook URL shown by n8n:

```bash
curl -X POST "https://YOUR_N8N_DOMAIN/webhook-test/lead-intake" \
  -H "Content-Type: application/json" \
  --data '{
    "name": "Samir Aliyev",
    "email": "samir.aliyev@example.com",
    "company": "Small Local Shop",
    "budget": 150,
    "project_type": "website",
    "message": "Need a simple contact page update."
  }'
```

You can also copy either object from `sample_payload.json` and send it as the request body.

## Expected Results

The high-priority sample scores `9/10`:

- Base score: `1`
- Budget over `$2000`: `+5`
- Project type `automation`: `+2`
- Message over `100` characters: `+1`

The low-priority sample scores `1/10`.

Each successful run sends one owner email and appends one row to the `Leads` sheet with the calculated `score`, `priority`, and `received_at` timestamp.
