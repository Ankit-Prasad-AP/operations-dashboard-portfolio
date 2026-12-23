# Replacements

Everything in `data/` is synthetic. The two production schedules are the shared synthetic plant used by the other tools on this site (same sheet layout as the plant's weekly workbook). Everything else was invented for this demo in the layouts the tool reads. No row was copied from a real file.

| Category | Real → demo | Method |
|----------|-------------|--------|
| Production schedules | → the site's synthetic schedules for weeks 42 and 43 | Shared dataset; material numbers that now equal real ones renumbered with the site-wide table |
| Item codes, formulas | → the synthetic dataset's `A####` codes and neutral formula names | Shared dataset |
| Cream suppliers | → five fictional names (Northfork Creamery, Bluestem Dairy, Copper Hill Cream, Elm Bend Dairy, Saltmarsh Creamery) | Fixed fictional pool |
| Purchase-order numbers | → new 6-digit numbers in a range the plant does not use | Generated |
| Tanker weights, delivery times, trailer numbers | → invented, around a 48,000 lb demo tanker | Generated |
| Tanks and silos | → generic names (Silo 1–3, Tank C1–C2, Tank D1–D3) and invented readings | Generated |
| Line reports, purchasing updates | → short invented messages in the shape of the real ones | Written for the demo |
| Plant constants (tanker size, batch sizes) | → round demo values, editable in the settings | Replaced |
| Cream per formula | → butterfat in the formula name ÷ 40% cream | Demo rule (the plant uses its own cream usage sheet) |
| Company, site, people, systems, file names | → "the plant", "Purchasing", "Production Planning", neutral file names | Word list |
| Planted situations | a tanker that arrived with no PO on the paperwork, a late tanker, two cancelled POs, a tank not read at shift change, a load received 3.4% under the form weight | Generated |

The replacement maps are not published. A scan of the published folder for the company, site, supplier and people names, real item and material codes, real PO numbers, system names and real file names returns zero hits.
