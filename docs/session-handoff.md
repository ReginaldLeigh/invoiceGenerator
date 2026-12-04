# Session handoff: Morph - Invoice PDF Generator

_Last updated: Dec 4, 2026 (version 3.6)_

The latest code is always on GitHub: `ReginaldLeigh/invoiceGenerator`, branch `main`. A copy of these notes is in
the claude.ai project docs (`claude/session-handoff.md`).

## What the app does
A Google Apps Script web app. A user uploads a CSV or Excel export (one record per row), types the column letter of
each field (or picks a saved preset), chooses English or French, and gets Canadian invoice PDFs. Each job gets a
Drive folder under **My Drive / Morph - Invoice PDFs** with:
- the PDFs (`INV-1001 - Maple Productions.pdf`, plus a ZIP when there are several), or one combined PDF;
- an editable Google Sheet of the invoices, with a **Rebuild PDF** link that rebuilds the PDFs in place;
- a copy of the uploaded file (`Original data - <file>`).
A link is emailed to the signed-in user.

## Where things stand: version 3.6, built and tested, not deployed

**Invoice**
- Letter portrait. Full header on page 1 (logo, invoice details, client and company blocks, PRIVATE & CONFIDENTIAL);
  condensed header on later pages (small logo and invoice details, **no client name**). "Page X of Y" top right.
- Body: Candidate | Work Order | Purchase Order | Period | Type | Unit(s) | Rate | Amount.
- **Period** is always a range in **MM/DD/YY**, even for one day (`09/01/26 - 09/01/26`); it wraps onto two lines
  (column widths are fixed). Header dates stay **MM/DD/YYYY**.
- **Units** show exactly two decimals in the body and the units summary (`24.50`, `1,250.00`), rounded half up for
  display only; amounts use the exact value. Tax rates keep up to three decimals (`9.975%`).
- **Group line items by**: no-group lines first, then groups sorted: numbers, then letters, then other characters;
  character-by-character within each set (`P-10` before `P-2`), ignoring case and accents.
- **Line order**: within the no-group section and within each group, lines sort by name → Type → earliest date
  (no name last). Types: Regular (or Régulier), Overtime (or Temps supplémentaire / Temps supp), then the rest A–Z, then blank.
  Spellings live in the REGULAR / OVERTIME lists in `compareTypes_` and can be written any way. The units summary uses the same Type
  order, with "Other" (blank) last. The editable spreadsheet keeps the file's order.
- Extra details (up to 10) under each line; a blank label prints only the value.
- Units summary with a Total, then Subtotal, tax lines and Total (CAD). Footer (bank details, remittance line,
  disclosure) at the bottom of the last page.
- **French invoices**: all invoice text in French (e.g. "PRIVÉE & CONFIDENTIELLE", "N° d'institution bancaire",
  "N° de succursale bancaire", "Page 1 de 2"). Money, units and dates use the English style in both languages.

**Taxes**: codes EXEMPT, GST/TPS, HST/TVH, NSHST/NETVH, ONHST/ONTVH, PEI/IPE, QST (= GST + PST, or TPS + TVQ in
French). Blank or unknown codes → EXEMPT with a note; the first code on an invoice applies to all of it. Rates are
shared by everyone and editable by tax admins only; each job keeps the rates it was made with.

**Everything outside the invoice is English**: the web page, emails, the editable spreadsheet (French jobs keep a
French tax-code dropdown), file and folder names. The app's name is **Morph - Invoice PDF Generator** everywhere
users see it.

**Form**
- Preview of every column (safety cap at ZZ); click a column letter to fill the box you're in; pinned preview.
- Labels are filled in from the column header as editable text; typed or cleared labels are never overwritten.
- Presets: up to 30 per user, private (Apps Script user properties), one default that fills the form on open,
  a header check that warns when a file's columns don't match the preset.
- Clear form (two clicks; keeps the file), Reload file / Remove file, Generate, Rebuild.

**Behind the scenes**
- Runs as the user accessing the app; each job has its own run id, folder and spreadsheet.
- JSON logs with run id, user, timestamp and progress stages; unexpected errors are emailed to `DEV_EMAIL`
  (at most once per 10 minutes per error and user).
- Run metrics `[runId, user, clientId, invoiceCount, runTimeMs]`, one row per client per Generate, handed to
  `sendRunMetrics_` in `Config.gs`.
- JSDoc comments on every function; code reference at `docs/api/index.html` (rebuild with `node tools/build-docs.js`).

**Tests**: `node tests/run.js` passes 60/60 (Apps Script stand-ins, whole jobs end to end, documentation check).
Browser checks of the form pass. Chrome renders at Letter width: no overflow, footer 0pt from the bottom of the last
page, page-2 header 54pt, Period ranges on two lines, `999,999.99` fits the Unit(s) column.

## Version history
| Version | Main changes |
|---|---|
| 1 | First web app: upload, column mapping, PDFs, editable sheet, rebuild |
| 3 | Canadian tax codes, shared tax rates, new invoice layout, presets |
| 3.1 | English emails, logs, error emails, run metrics, layout polish, pinned preview |
| 3.2 | Preview to column BB, Clear form |
| 3.3 | Preview of every column, editable auto-filled labels, blank labels print no label; Reload / Remove file |
| 3.4 | English outside the invoice, Morph naming, shorter file names, JSDoc and code reference; French wording fixes |
| 3.5 | Period always a range in MM/DD/YY, sorted groups, no client name on page 2+, units with two decimals; lines sorted by name |
| 3.6 | Lines sorted by name → Type → date (Regular, Overtime, then A–Z; French Régulier / Temps supplémentaire); units summary in the same Type order |

Plans: `docs/plan.md`, `docs/plan-v3.1.md` … `docs/plan-v3.6.md` (also in the project docs).

## Not done yet (next steps)
1. **Deploy** (README → Setup): New deployment → Web app, *Execute as: User accessing the web app*. The Drive and
   Sheets advanced services are already in `appsscript.json`. Name the project and deployment
   "Morph - Invoice PDF Generator" in the Apps Script editor.
2. **Check real Google PDFs**: generate samples 1–10 and check that pages break between rows, "Page X of Y" is top
   right, the footer is at the bottom of the last page (else set `FOOTER_AT_PAGE_BOTTOM: false`), and the two-line
   Period ranges look right.
3. **Developer settings in `Config.gs`**: replace the stand-in company, government numbers, bank details and footer
   text; add the logo (`LOGO_DRIVE_FILE_ID`); add tax admins (`TAX_ADMINS` or the script property); connect
   `sendRunMetrics_` to the BigQuery library.
4. **Check logs and error emails** in Apps Script → Executions (e.g. rebuild a job whose folder was deleted).

## Files
| Path | What it is |
|---|---|
| `Code.gs`, `Config.gs`, `Index.html`, `appsscript.json` | The Apps Script project (`.claspignore` pushes only these) |
| `README.md` | Setup, usage, formats, presets, rebuild, logs, developer setup, samples, testing, limits |
| `tests/run.js`, `tests/gas-stubs.js` | Node tests with Apps Script stand-ins |
| `tools/build-docs.js`, `jsdoc.json` | Code reference builder and standard JSDoc config |
| `docs/api/index.html` | Code reference (also published as a private artifact page) |
| `docs/plan*.md`, `docs/session-handoff.md` | Plans and these notes |
| `sample-1` … `sample-11` | Sample data (sample 7 is an Excel file with hidden rows; sample 11 checks French Type order) |
