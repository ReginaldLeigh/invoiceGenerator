# Plan v3.6: sort by service Type

## Request (Dec 4)
Add a sort rule for the service Type (Line type), and keep "Group line items by" sorting correctly.

## Decisions (confirmed by the user)
- Invoice lines sort by **name → Type → earliest date**, within the no-group section and within each group.
  Group order is unchanged (no group first, then numbers, letters, other; character by character).
- **Type order:** Regular, then Overtime, then every other type alphabetically, then lines with no type.
  - "Regular" and "Overtime" match ignoring capitalisation and extra spaces; other spellings (Reg, OT, Régulier)
    sort alphabetically with the other types.
  - Other types sort like names and groups: ignoring capitalisation and accents, numbers first.
- **Units summary** uses the same order: Regular, Overtime, others alphabetically, then "Other" / "Autre"
  (blank types) last; Total at the bottom.
- Unchanged: group order, totals, the editable spreadsheet's row order. Rebuild sorts the same way.

## Changes
- `Code.gs`: new `compareTypes_`; `compareLines_` adds the Type step; `unitsSummary_` sorts its rows.
- Tests: Type order on lines and in the summary, name → Type → date, capitalisation/spacing, blank types,
  totals unchanged, and group order still correct with the new line order (unit and real-file checks).
- README, JSDoc and code reference, handoff notes.
