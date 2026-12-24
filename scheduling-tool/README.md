# Weekly Production Scheduler

**Next week's schedule for four filling lines, built from the morning's files, with every changeover checked against the plant's own history.** Drop the daily exports on the page and it works out what has to be made, which line and schedule each run goes on, in what order, with what changeover and how long each takes, then fills the floor's own weekly schedule workbook.

![Schedule against the floor's own schedule](screenshots/04-schedule-vs-floor.png)

[Open the demo](./index.html) · it loads the sample plant on open (a few seconds), runs everything and lands on the schedule. The pages along the top are the same ones a planner steps through; every number can be changed and the week re-runs.

## The problem

The weekly schedule was built by hand. The planner pulled open orders, forecast, on hand and the line rules into a chain of Excel scripts, then the scheduler set the order of runs from experience: which formula can follow which, when a full clean is needed, what has to be isolated, how long each changeover takes. That knowledge sat with one person and in past schedules, not in any file. A wrong order costs line hours or a hold; a missed item means a short order.

## The pages

| # | Page | What the planner gets |
|---|------|-----------------------|
| 1 | Files | Drop the whole daily set on one bar: each file is recognised by what is inside it and lands in its box. Missing files are named. |
| 2 | Item Line Master | Every active item and the lines it may run on (Priority / Yes / Non-Priority / No), kept from week to week. New items on the master code are called out. |
| 3 | Calendar & Rules | Lines, schedules per line and hours, batch minimums, cleaning clock, buffers, and a planner instructions file for one-off conditions (an item held, a line down, a run at a set time). |
| 4 | Demand & Overrides | Cases to make per item, built from open orders, forecast and stock, next to each contract customer's own weekly plan. Organic runs only when the cream is in. |
| 5 | Changeover Matrix | The formula-to-formula matrix: which changeover each pair needs, its minutes, and whether the floor has done it before. A transition can be tried by hand. |
| 6 | Schedule | The week by line and schedule, re-timed live. Runs can be moved, swapped, re-ordered or edited; each move is checked first. The floor's own schedule for the same week is shown as an answer key. |
| 7 | Item View | One item: its lines, forecast, how its cases to make were built, where it landed this week and its run history. |
| 8 | Item Dashboard | In the plant this page hosts the item dashboard. In the portfolio it links to the [Item Intelligence demo](../item-intelligence/index.html). |
| 9 | Final Check | Is the week good to go: make-by dates, formula changes the floor has never run, batch sizes, shelf life, template gaps. Then it fills the floor's weekly schedule workbook. |
| 10 | Export | The final schedule, the floor schedule-line workbook, cases to make, the item line master and the settings, as files. |

![Every changeover is checked](screenshots/07-final-check.png)

## How it decides

```
Daily exports (xlsx)                 Logic (in the browser)                       Outputs
────────────────────────────         ──────────────────────────────────────       ──────────────────────────
Product availability (orders)  ─┐    cases to make per item: orders, forecast,    Schedule by line (page 6)
Forecast, LTO, sold to date     │    stock, buffers, shelf life                   Final check (page 9)
On hand + POs, equivalent stock │    line choice from the item line master        Floor weekly schedule
Master code (weights/measures)  ├─▶  order inside each schedule from the      ─▶  workbook (.xlsm)
Bill of materials               │    changeover matrix: cleaning, isolation,      Final schedule, schedule
This week's / next week's       │    minutes, run position                        lines, cases to make
  floor schedules               │    batch minimums, line hours, cleaning clock   (.xlsx)
Contract customers' plans       │    each line filled to its clock; spare hours   Settings + overrides
Item line master               ─┘    go to the items with the least cover         (.json)
```

- **Changeovers from history.** The matrix holds every formula pair. Where the floor has run a pair before, the tool uses what was done; where it never has, the pair is flagged for review instead of guessed.
- **The floor's schedule is the answer key, not an input.** The tool builds its own week and is scored against the floor's: open-order cases not covered, items left under a week of cover, hours used per line.
- **One-off conditions in a file.** Holding an item, a line down or a run at a fixed time goes in a small instructions file the page reads, so the tool's logic does not change week to week.
- **Nothing leaves the browser.** One HTML file; the files are read in the browser and nothing is stored.

## My role

I plan production at the plant and I am the user of this tool. I decided what it reads, what each page shows, and the rules: line choice, buffers, batch minimums, the cleaning clock, how a schedule is filled, what counts as a safe changeover. I worked out the changeover rules with the plant's scheduler and checked the tool's weeks against what the floor actually ran.

> Designed, specified and validated by me on live production data. Built with an AI coding assistant.

## Tech notes

- One HTML file, no build step, no server. SheetJS and ExcelJS read and write the workbooks in the browser; JSZip fills the floor workbook so its own layout and formulas are kept.
- This demo adds a loader that fetches the sample files from `data/` on open, fixes the clock to the snapshot morning (Wed Oct 14, 2026), presses **Run everything** and opens the schedule. The planning logic is unchanged.
- Sample data: 486 aerosol items, 4 lines (A–D), the schedule weeks of Oct 10 and Oct 17, 2026, three contract-customer plans, and 41 weeks of past schedules as the history the changeover checks learn from. See [REPLACEMENTS.md](REPLACEMENTS.md) for what was replaced and how.
- Codes in the demo are `A####`; formulas keep their fat percentage and style.
