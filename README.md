# Low‑carbon Mining Equipment Tracker (v2)

- Light/dark **theme toggle** (auto mode respects OS setting)
- **Search** box (OEM, model, country, any field)
- **Filters**: power type and equipment type
- **CSV export** (current view)
- **Cached mode** backed by Netlify **Blobs** (optional) + a weekly **scheduled refresh** function

## Endpoints
- JSON: `/.netlify/functions/lcequipment?battery=1&hydrogen=1&dieselhybrid=1&methanol=1&dump=1&dozer=1&grader=1&loader=1&excavator=1&cached=1&q=`
- CSV:  `/.netlify/functions/lcequipment?format=csv&...`
- Trigger refresh: `/.netlify/functions/lcrefresh`

## How updates work
- By default, the function persists the curated dataset into Netlify **Blobs** and serves it when **Use cached** is ON.
- The weekly cron in `netlify.toml` invokes `lcrefresh` (you can change the schedule).
- To integrate scrapers later, replace `seedRows()` with fetchers in `lcrefresh.js`.
