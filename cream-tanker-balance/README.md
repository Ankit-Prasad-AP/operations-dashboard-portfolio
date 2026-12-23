# Cream Tanker Balance

**Will the cream in the tanks, plus the tankers on the way, cover what the lines still have to make?** Every morning the plant has to answer that in one number before it orders more cream or pushes a delivery back. This tool reads the morning's files, cuts each line's schedule at the batch it has reached, matches every cream purchase order against the receiving log, and gives the answer as one line: **X.X tankers (N lbs ÷ tanker size)**.

![Cream Tanker Balance, the balance view](screenshots/01-balance.png)

[Open the demo](./index.html) · it reads the sample plant's eight morning files on open (about a second) and starts on the balance. Press **Present** at the top for a click-through walkthrough: arrow keys, Space or a presentation clicker move through it.

## The problem

Cream arrives by tanker, many loads a week from several suppliers. Too little and a line stops mid-schedule; too much and cream ages in the silos. The answer depends on six things that live in six places: two weekly production schedules, the purchase-order form for each week, the receiving log, the tank readings from the shift change, the line leads' reports of how far each line has mixed, and purchasing's notes about cancelled or late loads.

Doing it by hand meant working out, line by line, which batches were already mixed, totalling the cream still needed, then going down the PO list one load at a time to decide which tankers were still to come. It was slow, and the same questions came up every day: was that load cancelled? Is the truck at the dock counted? Which PO is the tanker that arrived without paperwork?

## The views

| View | What the planner gets |
|------|-----------------------|
| [Balance](./index.html#balance) | The one-line answer, a verdict (short or covered, and by how much), a waterfall of where the number comes from, coverage by week, cream still needed by line, and the follow-ups that could move the number today. |
| [Schedule cut](./index.html#cut) | Each line's position from its report, every sheet of both weeks as done, mixing now or to run, and the batch groups of any sheet with the cut marked. |
| [Tankers](./index.html#tankers) | Every PO on both weekly forms on one board: at the dock, late, due later, in tanks, cancelled. A load that arrived with no PO is matched to the open PO with the same supplier, nearest weight and due time. |
| [Tanks](./index.html#tanks) | The shift-change readings by area. A tank that was not read counts as empty and is flagged; type the reading when it comes in and the balance updates. |
| [Checks](./index.html#checks) | Everything that does not line up, with what to do and how far it can move the balance, plus a supplier follow-up note ready to paste. |
| [Print sheet](./index.html#sheet) | The whole morning on one printed page. The **Day sheet (Excel)** button saves the same day as a workbook. |
| [Inputs & settings](./index.html#inputs) | The eight files and what was read from each. Replace any file and everything recalculates. Tanker size, batch sizes and the cream's butterfat are settings. |

![Schedule cut](screenshots/02-schedule-cut.png)

## The rules it applies

1. **Cut the schedules from the top.** Each line reports the batch it has mixed to. Batches are counted from the top of that line's sheet; back-to-back rows with the same formula are mixed together, so they are one group. Lines A to C round a part batch up; line D rounds to the nearest batch. The batch being mixed right now counts as used.
2. **Earlier sheets are done.** Sheets before the one a line reports are finished. A line that has already moved to next week's schedule has all of this week cleared.
3. **Cream still needed** is the cream in every batch below the cut, this week and next.
4. **A tanker is on the way** if it is on a form and is not in the receiving log as unloaded, not rejected and not cancelled by purchasing. That covers loads at the dock, late loads and loads due later.
5. **Balance = cream in tanks + tankers on the way × tanker size − cream still needed**, always written as tankers with the pounds and the tanker size beside it.

## Where it's used

- Run every working morning for the plant's four lines, from the same files the plant already produces.
- The answer is always written the same way, so the morning number can be compared day to day.
- Cancelled loads, a truck at the dock and a load that arrives without a PO are handled the same way every time instead of from memory.
- The checks and the supplier note turn the morning's loose ends into a short list of things to do.

## Inputs → logic → outputs

```
Morning files                          Logic (in the browser)                       Outputs
──────────────────────────────         ─────────────────────────────────────        ──────────────────────────────
This week's schedule (xlsx)       ─┐   cut each line at its reported batch          Balance: X.X tankers (N lbs ÷ size)
Next week's schedule (xlsx)        │   same formula back-to-back = one group        Waterfall + coverage by week
Line reports (text)                │   cream per batch below the cut                Schedule cut by line and sheet
Cream PO forms, both weeks (xlsx)  ├─▶ PO status from receiving + purchasing    ─▶  Tanker board
Cream receiving log (xlsx)         │   no-PO load → nearest open PO                 Checks + supplier follow-up note
Tank readings (xlsx)               │   tanks + on the way − still needed            Print sheet, Excel day sheet
Purchasing updates (text)         ─┘
```

## My role

I run the plant's cream check and I set every rule in it: where the cut goes, how batches are counted on each line, what counts as a tanker on the way, how cancelled and late loads are treated, and the one-line format of the answer. The daily result goes into the plant's own cream tanker workbook, and I check it against what the lines and the receiving log actually show.

> Designed, specified and validated by me on live production data. Built with an AI coding assistant.

## Tech notes

- One HTML file, no build step, no server. SheetJS reads and writes the Excel files in the browser; nothing is uploaded.
- At the plant this check runs as a set of scripts and the plant's own Excel workbooks. This page is a browser version of the same rules, written so the check can be shown and tried without them.
- The demo adds a loader that fetches the sample files from `data/` on open, a fixed clock (Wed Oct 14, 2026, 9:30 AM), the walkthrough and the bottom bar.
- Demo values: tanker 48,000 lbs, batches 8,000 lbs (A to C) and 16,000 lbs (D). Cream per row is the mix weight times the formula's butterfat ÷ the cream's butterfat (40%); formulas with no butterfat figure count as non-dairy. At the plant the cream per row comes from the plant's own cream usage sheet.
- Sample data: the two weekly schedules of the shared synthetic plant (39 sheets, 184 rows), 79 invented purchase orders from five invented suppliers, 20 receiving records, 8 tank readings, four line reports and three purchasing notes. See [REPLACEMENTS.md](REPLACEMENTS.md).
