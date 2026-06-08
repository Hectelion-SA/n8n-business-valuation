# n8n Business Valuation — Automated Indicative Valuation Report

> Turn a web form submission into a branded, PDF indicative business-valuation report — generated, refreshed, exported and emailed to the prospect in under a minute, fully hands-off. An [n8n](https://n8n.io) workflow used in production by Hectelion SA, available bilingual (FR / EN).

[![Built by Hectelion SA](https://img.shields.io/badge/built%20by-Hectelion%20SA-182E4E)](https://www.hectelion.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![n8n workflow](https://img.shields.io/badge/n8n-workflow-EA4B71)](https://n8n.io)
[![Google Workspace](https://img.shields.io/badge/Google-Slides%20%7C%20Sheets%20%7C%20Drive-1A73E8)](https://workspace.google.com)
[![Languages](https://img.shields.io/badge/languages-FR%20%7C%20EN-blue)](#bilingual-by-design)

A prospect fills out a short form on your website ("How much is my company worth?"). Behind the scenes, every advisory firm then does the same manual loop: read the answers, plug them into a valuation spreadsheet, copy the branded slide template, paste the numbers, refresh the charts, export to PDF, write the cover email, attach, send, archive. **15–20 minutes of analyst time per lead — and it never happens at 11pm on a Sunday when the lead is hot.**

This **n8n workflow** automates the entire loop end-to-end:

1. **Receives** the form submission via webhook (one entry point per language — FR & EN)
2. **De-duplicates** by submission ID against a Google Sheet log → an idempotent pipeline that never sends the same report twice (form retries, double-clicks, webhook replays)
3. **Integrity-checks** the payload — fingerprints the webhook body against the row Tally wrote to Google Sheets, plus a honeypot field → silently drops spam and tampered submissions
4. **Copies** a branded Google Slides template (your deck, your charter)
5. **Replaces** every `{{PLACEHOLDER}}` in the deck with the computed valuation values (company name, financials, multiples, valuation range…) via the Slides `batchUpdate` API
6. **Refreshes** every linked Google Sheets chart embedded in the deck (so the graphs reflect the new numbers)
7. **Exports** the finished deck to PDF
8. **Emails** the PDF to the prospect with a personalised cover message (Microsoft Outlook)
9. **Archives** a timestamped copy of the PDF to Google Drive, then **deletes** the temporary Slides copy → no orphan files piling up in your Drive

**The valuation logic itself lives in your Google Sheets model** (formulas: normalised EBITDA, sector multiples, DCF assumptions, weighting). n8n is the orchestration + delivery layer that turns that model into a polished, sent, archived client deliverable. Swap in your own spreadsheet model and slide template and the workflow is yours.

**Built for**: M&A boutiques, valuation firms, corporate-finance advisors, accountants and brokers who run a "free indicative valuation" lead magnet and want instant, branded, zero-touch delivery.

**Built by**: [Hectelion SA](https://www.hectelion.com) — independent Franco-Swiss M&A advisory, Lausanne (Switzerland).

---

## Architecture

```
   Web form (Tally)                         Web form (Tally)
   "Valuation – FR"                          "Valuation – EN"
         │ POST                                    │ POST
         ▼                                          ▼
 ┌───────────────────┐                    ┌───────────────────┐
 │ Webhook  /…-FR     │                   │ Webhook  /…-EN     │
 └─────────┬─────────┘                    └─────────┬─────────┘
           ▼                                         ▼
   Extract fields (Set)                      Extract fields (Set)
           ▼                                         ▼
   Normalize honeypot ─ anti-spam            Normalize honeypot
           ▼                                         ▼
   Fingerprint + read n8n_sent_log           Fingerprint + read log
           ▼                                         ▼
   IF already sent ──► respond 200 (stop)    IF already sent ──► stop
           │ no                                      │ no
           ▼                                         ▼
   Append to sent log                        Append to sent log
           ▼                                         ▼
   Read "metadata" sheet (Key→value)         Read "metadata" sheet
           ▼                                         ▼
   Webhook ⇄ Sheet match check               Match check
           ▼                                         ▼
   Copy Slides template (FR) ──► rename       Copy Slides template (EN)
           ▼                                         ▼
   Build batchUpdate (replaceAllText)        Build batchUpdate
           ▼                                         ▼
   Replace {{placeholders}} in deck          Replace placeholders
           ▼                                         ▼
   Detect + refresh linked charts            Detect + refresh charts
           ▼                                         ▼
   Export deck → PDF                          Export deck → PDF
           ├──────────────┐                          ├──────────────┐
           ▼              ▼                          ▼              ▼
   Email PDF (Outlook)  Archive PDF           Email PDF        Archive PDF
           ▼            to Drive (timestamp)          ▼          to Drive
   Delete temp deck                           Delete temp deck
```

64 nodes total — two mirrored language branches (FR / EN) sharing the same logic.

---

## What's in this repo

| File | Purpose |
|---|---|
| [`workflow.json`](workflow.json) | The importable n8n workflow — **sanitized**: all credentials, Google file IDs, webhook IDs and personal contact details are replaced with `{{PLACEHOLDERS}}` |
| [`docs/SETUP.md`](docs/SETUP.md) | Step-by-step setup: credentials, placeholders to fill, Google Sheets / Slides template structure, Tally form wiring |
| [`LICENSE`](LICENSE) | MIT |

> ⚠️ This is a **sanitized template**, not a drop-in. You bring your own Google Slides deck, Google Sheets valuation model, credentials and form. See [`docs/SETUP.md`](docs/SETUP.md).

---

## Quick start

1. **Import** — in n8n: *Workflows → Import from File →* `workflow.json`.
2. **Connect credentials** — create and select your own (see table below). The export ships with credentials stripped, so each node will prompt you to pick one.
3. **Fill the placeholders** — search the workflow (or `workflow.json`) for `{{` and replace each with your own IDs / signature. Full list in [`docs/SETUP.md`](docs/SETUP.md).
4. **Wire your form** — point your Tally (or any) form webhook at the FR / EN webhook URLs.
5. **Activate** — flip the workflow to *Active* and submit a test entry.

### Credentials required

| Credential type | Used for |
|---|---|
| **Google Drive OAuth2** | Copy / rename / delete the template deck, upload the archived PDF |
| **Google Sheets OAuth2** | Read the `metadata` and `n8n_sent_log` tabs, append sent log |
| **Google OAuth2 (generic)** | HTTP calls to the Slides API (`batchUpdate`, chart refresh) and Drive PDF export — needs Slides + Drive scopes |
| **Microsoft Outlook OAuth2** | Send the report email to the prospect |

---

## Bilingual by design

Two independent entry points, two template sets, one shared logic. Each language has its own:

| Asset | FR | EN |
|---|---|---|
| Webhook path | `…-FR` | `…-EN` |
| Google Slides template | `{{FR_SLIDES_TEMPLATE_ID}}` | `{{EN_SLIDES_TEMPLATE_ID}}` |
| Google Sheets model | `{{FR_SPREADSHEET_ID}}` | `{{EN_SPREADSHEET_ID}}` |
| Cover email body | French | English |

Add a third language by cloning a branch and swapping the template/sheet IDs.

---

## Why it's robust (not just a happy-path demo)

- **Idempotent** — a `Submission ID` log in Google Sheets guarantees one report per submission, even under webhook retries or double form submits.
- **Anti-spam / anti-tamper** — a honeypot hidden field plus a fingerprint cross-check between the raw webhook payload and the row Tally persisted to Sheets. Mismatches respond `200` and stop silently.
- **Self-cleaning** — every run deletes its temporary Slides copy after export, so your Drive doesn't fill with throwaway decks; only the final PDF is archived (timestamped, collision-proof).
- **Charts stay live** — linked Google Sheets charts in the deck are detected and force-refreshed before export, so the PDF always shows the current numbers.

---

## Privacy & Security

- 🔒 **No secrets in this repo** — the published `workflow.json` is sanitized: credentials stripped, all Google file/folder IDs and webhook IDs replaced with placeholders, personal signature removed. Never commit a raw n8n export (see [`.gitignore`](.gitignore)).
- 🔒 **Your data stays in your Google / Microsoft tenant** — the workflow only orchestrates your own Workspace + Outlook; no third-party data processor is introduced.
- 🔒 **Client PDFs archived in your Drive** — under a folder you control, never leaving your account.

---

## Roadmap

- [x] FR + EN bilingual report generation & delivery
- [x] Idempotent dedup + honeypot / fingerprint anti-spam
- [x] Linked-chart refresh before PDF export
- [ ] CRM push (HubSpot / Pipedrive) on each generated report
- [ ] Slack / Teams internal notification with the lead + valuation range
- [ ] Auto follow-up sequence if no reply after N days
- [ ] DE / IT language branches

---

## About Hectelion SA

[Hectelion SA](https://www.hectelion.com) is an independent Franco-Swiss M&A advisory firm based in Lausanne, focused on **mid-cap transactions** (CHF 2M to CHF 500M):

- **Sell-side & buy-side mandates** for SMEs and family-owned businesses
- **Company valuations** (DCF, comparable transactions, comparable trading, intangibles)
- **Due diligence** (financial, legal, operational) and dataroom preparation
- **Transaction structuring** (share deal vs asset deal, MBO/LBO, earn-out, ratchets)

Want this deployed for your firm, with your valuation model and brand charter — or a custom automation around your deal pipeline? [Book a 30-min discovery call](https://calendly.com/aristide-ruot-hectelion).

Founder: [Aristide Ruot](https://www.linkedin.com/in/aristideruot/) — `aristide.ruot@hectelion.com`

---

## License

MIT — see [LICENSE](LICENSE). Use it, fork it, adapt it to your own valuation model and brand. Attribution appreciated but not required.

---

## Keywords (for GitHub search)

`n8n` · `n8n-workflow` · `n8n-template` · `business-valuation` · `company-valuation` · `valuation-report` · `m-and-a` · `mergers-and-acquisitions` · `corporate-finance` · `automation` · `workflow-automation` · `no-code` · `low-code` · `google-slides-api` · `google-sheets` · `google-drive` · `pdf-generation` · `report-automation` · `lead-generation` · `lead-magnet` · `tally-forms` · `webhook` · `microsoft-outlook` · `franco-swiss` · `hectelion`
