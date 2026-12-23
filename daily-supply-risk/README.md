# Daily Supply Risk

**Every morning: what will we be short in the next 7 to 28 days, does the schedule fix it, and which materials and cans need attention.** One page reads the morning's exports, builds the equivalent-case deficit, the 7-day deficit list, the material coverage and the can count, and writes the emails and the files for the morning supply call.

![Daily Supply Risk, EQV deficit](screenshots/03-eqv-deficit.png)

[Open the demo](./index.html) · it loads the sample plant's morning files and runs the whole day on open (about 40 seconds). The two packs it builds are on the bottom bar.

## The problem

Each morning the product availability report (PA) had to be turned into an answer for the supply call: which items will be short in the next 7, 14, 21 and 28 days, whether this week's and next week's schedule covers them in time for the pickup, whether the materials for those runs are on hand or on order, and what the three contract customers' own plans add that is not on the PA yet. That was several Excel workbooks rebuilt by hand from the same exports, a material check in another file, a can count list in a third, and emails typed from all of them.

## The pages

| Page | What it shows |
|------|---------------|
| [Today's run](./index.html#today) | One drop zone for every morning file: each file is recognised by its content and sent to the boxes that need it. Run all builds every output at once and saves one zip. |
| EQV deficit | Equivalent-case deficit by product line for the next 7, 14, 21 and 28 days, the actual deficit once the contract customers' plans that are not on the PA yet are added, and the deficit added in each period. |
| Reviewed 7-Day deficit | The planner tags each item in the 7-day file SAFE, REVIEW or NOT SAFE with a reason, drops it back in, and gets the reviewed EQV summary, the presentation for the call, a data pack and a check sheet, as one zip. |
| Material callouts and coverage | Can, case, cap, valve and ingredient coverage for the scheduled runs at 7, 14, 21 and 28 days: what is short, by how much, the first run at risk and the next PO. |
| Can count | Which cans the warehouse should count first today and why (on hand, every 1% error in cans, the next run that uses the can), as an Excel list and a counting-team email. |
| Emails | Subject and body for each output, generic or with numbers, ready to copy. |
| [Key Account Eagle View](./index.html#key-account) | One retailer family over 13 weeks: forecast left, open orders, usable stock, scheduled and planned production, week-by-week supply against demand, and the material for the planned runs. |
| [Rework](./index.html#rework) | What can be reworked from which lots to cover a shortage, with shelf life checked. |
| [Transaction Check](./index.html#transaction-check) | Checks that every run cut from the schedule after the ERP update really has a production receipt, so a missing posting does not hide as a 7-day deficit. Prototype. |
| [Schedule Material Check](./index.html#schedule-material-check) | The independent material check for this week's and next week's schedule, run from the same files. |
| [PA In Compliance](./index.html#pa-in-compliance) · [Cans Not Moving](./index.html#cans-not-moving) · [Year-End Inventory](./index.html#year-end) | Shelf-life compliance of the stock that will ship, cans with no use on the schedule, and the year-end count sheets. These three read the combined ERP data workbook, which the demo does not include, so they open with their inputs only. |

![Today's run: every output built from one drop](screenshots/02-run-results.png)

![Reviewed 7-Day deficit](screenshots/04-reviewed-7-day.png)

## Where it's used

- Run every morning before the supply call; the reviewed 7-day file becomes the call's presentation and the EQV summary email.
- The review rules are the planner's own, written down: a run counts only if the schedule finishes it at least a day before the pickup, stock on hold or waiting for rework is flagged for review, and the planner's tag always wins over the tool's.
- The same morning files feed the material check, the can count and the key-account view, so every number in the emails matches.

## Inputs → logic → outputs

```
Inputs (xlsx)                               Logic                                       Outputs
──────────────────────────────────          ───────────────────────────────────         ──────────────────────────────
Product availability (PA)              ─┐   Route each file by its content to the       Daily pack (ZIP): Live PA,
Equivalent on hand + PO, On hand + PO   │     pages that need it                          EQV deficit summary, 7-day
Master code, Batching BOM, ERP BOM      │   EQV deficit: PA demand by pickup date       deficit, FG on-hand breakdown,
All lots, Packaging transition          ├─▶   against stock, in equivalent cases,  ─▶    material coverage, can count
This week + next week schedules         │     for 7 / 14 / 21 / 28 days                 Reviewed pack (ZIP): reviewed
Production transactions, Forecasts      │   Schedule cover: runs that finish a day      EQV summary, presentation,
Difference by account executive         │     before the pickup; actual deficit with    data pack, check sheet
Three contract-customer plans           │     the customers' plans not on the PA        Emails (generic or numbers)
Reviewed 7-day file (planner's tags)   ─┘   Material and can need for scheduled runs
```

## My role

I run this every morning. I specified what the call needs to see, the deficit horizons and the equivalent-case basis, how the schedule is allowed to cover a shortage, the SAFE / REVIEW / NOT SAFE rules and the wording of each reason, how the three contract customers' plans are netted, the can count priorities, and the layout of every output file. I checked each release against the morning's numbers before using it on the call.

> Designed, specified and validated by me on live production data. Built with an AI coding assistant.

## Tech notes

- One HTML file, no build step. SheetJS, ExcelJS, xlsx-js-style, JSZip and PptxGenJS run in the browser, served from this folder. The Schedule Material Check and Rework pages are separate apps embedded in the page.
- This demo adds a loader (fetches the sample files, drops them into the tool's own drop zone, presses Run all, then drops in the reviewed 7-day file), a fixed clock (Wed Oct 14, 2026, 9:30 AM), page addresses (`#today`, `#key-account`, …) and a bottom bar. Files the tool saves while the demo loads are held and offered on the bottom bar instead of downloading by themselves. The planning logic is unchanged.
- Demo-only presentation changes: the page title and header, the release notes removed from the review box, the file author shown as "Daily Supply Risk", and three old layers inside the embedded Schedule Material Check page that stop with an error on load (the plant version does the same) now log the error instead of stopping the page.
- The three contract-customer plans and the reviewed 7-day file were made for the demo from the sample dataset; the equivalent factor in the on-hand file was filled in as cans per case ÷ 12. See [REPLACEMENTS.md](REPLACEMENTS.md).
- Codes in the demo are `A####`; materials are five digits.
