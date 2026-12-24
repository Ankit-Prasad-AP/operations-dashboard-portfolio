# Planning Tools

Public portfolio of Ankit Prasad: production planning tools built by a planner, running on a synthetic plant dataset.

- **Landing page:** `index.html`
- **[Item Intelligence](item-intelligence/index.html)** — one item, every planning fact, one screen. Twelve pages. [How it works](item-intelligence/README.md)
- **[Plant Floor Performance](plant-floor-performance/index.html)** — attainment, speed, downtime and cleaning by line and shift. Prototype. [How it works](plant-floor-performance/README.md)
- **[13-Week Plan](13-week-plan/index.html)** — calendar-driven 13-week production plan with the reason behind every number. [How it works](13-week-plan/README.md)
- **[Weekly Production Scheduler](scheduling-tool/index.html)** — next week's schedule for four lines, every changeover checked against the plant's own history. Ten pages. [How it works](scheduling-tool/README.md)

Each tool folder holds the tool (`index.html`), its sample data (`data/`), screenshots and a GIF (`screenshots/`), `README.md` / `README.html` and `REPLACEMENTS.md`. `SCAN.txt` is the leak scan of the whole site.

Hosting: GitHub Pages from the repository root. All four tools load their `data/` files with `fetch`, so they need to be served over http(s), not opened from disk.

Designed and specified by me. Item Intelligence and the 13-Week Plan are validated on live production data; Plant Floor Performance is a prototype; the Weekly Production Scheduler is checked against the floor's own weekly schedules. Built with an AI coding assistant.
