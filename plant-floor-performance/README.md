# Plant Floor Performance

**Attainment, speed, downtime and cleaning, line by line and shift by shift.** It reads the shift scorecards from four production lines and shows how each line ran against target, what stopped it, and whether the cleaning time was planned.

> **Prototype.** It runs on made-up data and is not in use on a plant floor yet. The other tools on this site are.

![Plant Floor Performance, overview](screenshots/01-overview.png)

[Open the demo](./index.html) · it loads the sample plant on open (about 2 seconds). Press **Present** on the bottom bar for a 10-step tour.

## The problem

Each shift fills in its own Excel scorecard. Downtime is typed as free text, so the same stop is written many ways, and each line keeps its own file. Every scorecard makes sense alone, but nobody can add them up. Simple questions take hours: which line is behind, is it slow or is it stopped, which machine costs the most time, and did the cleaning run long?

## The views

| View | What it shows |
|------|---------------|
| [Overview](./index.html) | Safety, quality, delivery, cleaning, OEE and crew. Attainment by line and shift, then one square per shift. Click a square to open that shift. |
| Line A to Line D | The same view for one line: attainment by shift and day, shifts side by side, downtime reasons, top items. |
| Speed (CPM) | Cans per minute while running and over the planned shift, against target. Splits the lost cans into stops and slow running. |
| Items | What was made, on which lines, over how many shifts. |
| Downtime | Hours by category (machine, materials, changeover, quality, people, utilities), repeat stops on the same machine, and a machine-by-line table that separates one-line problems from shared ones. |
| Cleaning (CIP) | How many cleanings, how long, and how much ran over the allowance, by line and shift. |
| Data checks | Stops with no start or end time, two scorecards for one shift, impossible speeds, and shifts with no scorecard. |

![Speed against target](screenshots/03-speed-against-target.png)

![Downtime](screenshots/05-downtime.png)

![Cleaning, planned or not](screenshots/06-cleaning-planned-or-not.png)

## Inputs → logic → outputs

```
Inputs (xlsx)                      Logic                                        Outputs
─────────────────────────          ──────────────────────────────────           ───────────────────────────
One scorecard file per line   ─┐   Planned minutes = shift - planned stops      Ten views on this page
  one sheet per shift          │   Attainment = cans / (target CPM x            One pop-up per shift
  items and cases              ├─▶   planned minutes)                       ─▶   Excel download of the
  downtime: reason, start,     │   OEE = availability x performance x           current view
    end, picked from a list    │     quality                                    List of entries to check
  cleaning, safety, crew       │   Cleaning over the allowance = unplanned
Targets and lists per line    ─┘   Filters: dates, shift, line
```

A blank scorecard with the drop-down lists is in [`data/Shift_Scorecard_Blank.xlsx`](data/Shift_Scorecard_Blank.xlsx). Line, shift, item and downtime reason are picked from lists, so the entries can be added up.

## My role

I set out what the floor needed to see, the way downtime should be captured, and which checks the page has to show. The next step is to agree the targets, the cleaning allowance and the reason list with the production team before anyone uses it.

> Designed and specified by me. Built with an AI coding assistant.

## Tech notes

- One HTML file, no build step. SheetJS reads the Excel files in the browser. Nothing is uploaded.
- The totals on the page were checked against the formulas inside the sample workbooks, shift by shift: 282 scorecards, no differences.
- One-sided stops on line D, which has two sides, count as half.
- An item's attainment is the attainment of the shifts it ran in, because a scorecard has no start and end time per item.
- All targets, allowances and results are the demo's own. A few situations were planted so every view has something to show; see [REPLACEMENTS.md](REPLACEMENTS.md).
- The snapshot date is fixed at Wednesday, October 14, 2026, like the other tools here.
