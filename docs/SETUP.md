# Setup guide

This workflow is a **sanitized template**. To run it you supply your own Google
Slides deck, Google Sheets valuation model, credentials and form. Allow ~30–45
minutes for a first setup.

---

## 1. Import the workflow

In n8n: **Workflows → Import from File →** select [`workflow.json`](../workflow.json).

You'll see 64 nodes across two mirrored branches: **FR** (top) and **EN** (bottom).
Every node that needs auth will show a "no credential selected" warning — that's
expected, you connect your own below.

---

## 2. Connect credentials

Create these four credentials in n8n (**Credentials → New**) and select them on
the matching nodes.

| Credential | n8n type | Nodes using it | Scopes |
|---|---|---|---|
| Google Drive | `googleDriveOAuth2Api` | *Copier le template*, *Renommer le template*, *Upload file*, *Delete a file* (× FR/EN) | Drive |
| Google Sheets | `googleSheetsOAuth2Api` | *Selection du google sheet*, *(Read n8n_sent_log)*, *Append to n8n_sent_log*, *Google Sheet \| Tally…* (× FR/EN) | Sheets |
| Google OAuth2 (generic) | `googleOAuth2Api` | all **HTTP Request** nodes (Slides `batchUpdate`, chart refresh, Drive PDF export) | `presentations`, `drive` |
| Microsoft Outlook | `microsoftOutlookOAuth2Api` | *Send a message* (× FR/EN) | `Mail.Send` |

> The generic **Google OAuth2** credential is the one the HTTP nodes use
> (`authentication: predefinedCredentialType → googleOAuth2Api`). Make sure its
> OAuth consent / scopes include **Google Slides** and **Google Drive**, otherwise
> the `batchUpdate` and PDF-export calls return 403.

---

## 3. Fill the placeholders

Search `workflow.json` (or the canvas) for `{{` and replace each occurrence:

### Google resource IDs

| Placeholder | What to put | Where to find it |
|---|---|---|
| `{{FR_SLIDES_TEMPLATE_ID}}` | ID of your **French** Slides template deck | the long string in `https://docs.google.com/presentation/d/<ID>/edit` |
| `{{EN_SLIDES_TEMPLATE_ID}}` | ID of your **English** Slides template deck | same |
| `{{FR_SPREADSHEET_ID}}` | ID of your **French** valuation workbook | `https://docs.google.com/spreadsheets/d/<ID>/edit` |
| `{{EN_SPREADSHEET_ID}}` | ID of your **English** valuation workbook | same |
| `{{DRIVE_ARCHIVE_FOLDER_ID}}` | ID of the Drive folder where final PDFs are archived | `https://drive.google.com/drive/folders/<ID>` |

### Email signature (in both *Send a message* nodes)

| Placeholder | Example |
|---|---|
| `{{SENDER_NAME}}` | `Jane Doe` |
| `{{SENDER_TITLE}}` | `Partner \| Corporate Finance` |
| `{{SENDER_PHONE}}` | `+41 00 000 00 00` |
| `{{SENDER_EMAIL}}` | `jane@yourfirm.com` |
| `{{SENDER_WEBSITE}}` | `www.yourfirm.com` |
| `{{SENDER_ADDRESS}}` | `City \| Street 1 – 0000` |

---

## 4. Google Sheets structure

Each language workbook needs **three tabs**:

### a) Tally responses tab
The raw landing tab your form writes to (one row per submission). Referenced by
the *Google Sheet | Tally – Hectelion – Valo* node.

### b) `metadata` tab — the template fill map
Two columns drive the deck replacement:

| Key | value clean |
|---|---|
| `{{COMPANY_NAME}}` | `Acme SA` |
| `{{CLIENT_EMAIL}}` | `ceo@acme.com` |
| `{{FIRST}}` | `John` |
| `{{LAST}}` | `Smith` |
| `{{EBITDA}}` | `1 250 000` |
| `{{VALUATION_LOW}}` | `4.2M` |
| `{{VALUATION_HIGH}}` | `5.8M` |
| … | … |

- **`Key`** = the exact placeholder string as it appears in your Slides deck.
- **`value clean`** = the value to inject (formatted). The workflow builds one
  `replaceAllText` request per row and applies them all in a single Slides
  `batchUpdate`.
- Add as many rows as you have placeholders in the deck. **This is where your
  valuation model's outputs land** — drive these cells with your own formulas
  (normalised EBITDA, multiples, DCF, weighting…).

### c) `n8n_sent_log` tab — the dedup ledger
One column: **`Submission ID`**. The workflow reads it to detect already-processed
submissions and appends to it after each send. Leave it empty at first (header row only).

---

## 5. Google Slides template

- Build your branded deck once, with placeholders like `{{COMPANY_NAME}}`,
  `{{VALUATION_LOW}}`, etc. — matching exactly the `Key` column of the `metadata`
  tab.
- For dynamic graphs, insert **linked Google Sheets charts** (Insert → Chart →
  From Sheets). The workflow auto-detects every `sheetsChart` element and force-
  refreshes it before PDF export, so the charts always reflect the latest numbers.
- The workflow **copies** this template per run and deletes the copy afterwards —
  the original is never modified.

---

## 6. Form / webhook wiring

The two **Webhook** nodes expose one path per language (e.g. `…/webhook/<your-path>-FR`
and `…-EN`). Point your form's submission webhook (the template uses
[Tally](https://tally.so)) at the matching URL.

The *Set | submissionID* nodes expect this Tally payload shape:

| Field | Path |
|---|---|
| Submission ID | `body.data.submissionId` |
| First name | `body.data.fields[0].value` |
| Last name | `body.data.fields[1].value` |
| Email | `body.data.fields[2].value` |
| Company | `body.data.fields[5].value` |
| Honeypot (anti-spam) | `body.data.hiddenFields.website` (must stay empty) |

If your form has a different field order, adjust the indices in the two
*Set | submissionID* nodes accordingly. The honeypot `website` hidden field should
be invisible to humans — any submission that fills it is treated as spam.

---

## 7. Test

1. Set the workflow to **Active**.
2. Submit a test entry through the form (or POST a sample payload to the webhook).
3. Expected: a copied deck appears briefly in Drive → placeholders replaced →
   charts refreshed → PDF exported → email received with the PDF attached →
   temp deck deleted → timestamped PDF in your archive folder → `Submission ID`
   appended to `n8n_sent_log`.
4. Submit the **same** entry again → it should stop at the dedup check (HTTP 200,
   no second email).

---

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| `403` on the Slides `batchUpdate` / PDF export | Generic Google OAuth2 credential is missing Slides or Drive scope |
| Placeholders not replaced in the deck | `Key` strings in `metadata` don't match the deck text exactly (case, spaces, braces) |
| Charts not updated | Charts aren't *linked* Sheets charts, or the source range didn't recompute |
| Second report still sent | `n8n_sent_log` tab / `Submission ID` column name mismatch |
| Email not sent | Outlook credential scope `Mail.Send` missing, or recipient field empty |
