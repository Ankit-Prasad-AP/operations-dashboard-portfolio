# Replacements

Everything in `data/` is synthetic, built from the same synthetic plant as the other tools on this site. It keeps the file layouts, sheet names and header rows the tool reads, and replaces every value that could identify the company, its customers, suppliers, people or products.

| Category | Real → demo | Method |
|----------|-------------|--------|
| Company, plant, systems, people | → "the plant", generic role words (ERP, the scheduler) | Word list, applied to the data and to the tool's own text |
| Finished-item and material codes | → the same one-to-one maps as the other tools | Shared maps, never published |
| Formula names | brand tokens → neutral tokens; fat %, style and family words kept | Token dictionary, same as the other tools |
| Customers and contract customers | → fictional names (Harborline, Meridian, Northgate) | Fixed fictional pool |
| Customer item numbers inside the tool | → random numbers of the same length | Regenerated, one-to-one |
| Contract-customer plan files | → three new files in the three layouts the tool reads, built from the synthetic forecast | Generated |
| Past schedules (history the changeover checks use) | item codes and formulas mapped; cases rescaled per item and rounded to whole 12s; weeks after the snapshot dropped; file names replaced | Per-item factor, so the pattern of what followed what is kept but no real quantity is |
| Changeover matrix | formula names and notes mapped as above | Token dictionary and word list |
| Floor weekly schedule template | → a synthetic workbook in the same sheet layout (one sheet per schedule-line) | Generated; the plant's own template is not published |
| Embedded item dashboard | → removed; page 8 links to the Item Intelligence demo | Removed |
| Review export for the build assistant | → hidden | Hidden in the demo |
| Download file names and file properties | → neutral names, author "Production Planning" | Renamed |
| Dates | → snapshot Wed Oct 14, 2026; schedule week starts Mon Oct 19 | Fixed demo clock |

The replacement maps are not published. A scan of this folder and of one full set of downloaded outputs for the company, plant, customer, supplier and people names, the real item-code pattern, real material numbers, system names, work contact details and real file names returns zero hits.
