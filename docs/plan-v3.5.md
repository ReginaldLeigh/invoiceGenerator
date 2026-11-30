# Plan v3.5: body dates, group order, condensed header, units, handoff notes

## Context
User requests (Nov 30):
1. A line whose date range has one day shows a range: `09/01/26 - 09/01/26`.
2. Dates in the invoice body use MM/DD/YY; the header keeps MM/DD/YYYY.
3. "Group line items by" groups are listed in sorted order, numbers before letters; records with no group stay first.
4. The condensed header (page 2 onward) no longer shows the client name.
5. Units show two decimal places in the units summary and in the body's Unit(s) column.
6. The session handoff notes are rewritten and committed to GitHub.

## Decisions (answered by the user)
- Every line with a work date shows a range, including when Combine is off.
- The separator is a plain hyphen with spaces: `09/01/26 - 09/30/26`.
- Two-digit year (2026 → 26).
- **Column widths stay as they are**; a range wraps onto two lines in the Period column.
- Groups: no group first, then names starting with a number, then a letter, then anything else (`#12`, `(TBD)`).
  Within each set, names compare **character by character** (so `P-10` before `P-2`, `1000` before `200`),
  ignoring capitalisation and accents; ties keep first-appearance order. Lines inside a group keep file order.
- The units summary keeps its order (line types in order of first appearance).
- Only the page-2+ header loses the client name.
- Units: exactly two decimals with thousands separators (`24.50`, `1,250.00`), rounded half up, in the summary
  (rows and Total) and the body's Unit(s) column. Rounding is display-only: amounts, subtotals and taxes still use
  the exact value. The summary Total is rounded from the exact sum. Tax rates keep up to 3 decimals (`9.975%`).
- If `1,250.00` doesn't fit the Unit(s) column, ask before changing widths.

## Changes (Code.gs)
- `formatShortDate_` (MM/DD/YY) for the body; `formatDateSpan_` always returns `start - end` for ISO dates.
- `groupLines_` sorts groups with `compareGroupValues_` (class: digit / letter / other, then normalised code points).
- `condensedHeaderHtml_`: small logo + invoice details only; re-measure `PAGE.CONDENSED_HEADER`.
- `formatUnits2_` for the Unit(s) column and the units summary; `formatQty_` stays for tax rates.
- Check the row-height estimate (`lineHeight_`) against Chrome now that every dated row wraps.

## Tests and docs
- Update tests for single dates, en dash / long-year ranges, first-appearance group order, the condensed header.
- New tests: one-day ranges, short body dates vs long header dates, group order rules, page-2 header, units format.
- Chrome render of the long sample: wrapping, page breaks, page-2 header, Unit(s) fit.
- README, JSDoc, rebuilt code reference; handoff notes in `docs/session-handoff.md` and the project docs.
