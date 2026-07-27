# PEAK Outcomes Dashboard

An interactive dashboard of PEAK youth-development outcomes (ACA scales, program
indicators, and multi-year growth tracking).

**Privacy:** This site contains **no student names**. Participants are stored only
as anonymous IDs (P001, P002, …). Repeat participants across years are matched by a
privacy-preserving rule (typos and minor name variants count as the same student).

## What's here
- `index.html` — the whole dashboard (self-contained; charts load from a public CDN).

## Features
- **Overview / ACA Scales / Indicators / Growth** tabs with filters.
- **Report Builder** tab: tick the charts and stats you want, set a title and scope,
  and click **Download PDF** — the report is generated entirely in the visitor's
  browser (nothing is uploaded).

## Publish it on GitHub Pages (no command line needed)

1. Go to <https://github.com/new> and create a repository — e.g. `peak-dashboard`.
   Set it to **Public** (required for free GitHub Pages) and check **Add a README**.
2. In the new repo click **Add file ▸ Upload files**, drag in **`index.html`**
   (and this `README.md` if you like), then **Commit changes**.
3. Open the repo's **Settings ▸ Pages**.
4. Under **Build and deployment**, set **Source = Deploy from a branch**, pick
   branch **`main`** and folder **`/ (root)`**, then **Save**.
5. Wait ~1 minute, refresh the Pages settings screen, and your site URL appears:
   `https://<your-username>.github.io/peak-dashboard/`

That URL is your live dashboard. To update it later, upload a new `index.html`
(same filename) the same way — Pages redeploys automatically.

## Updating the data later
The published file is generated from the raw Qualtrics export by the admin tool in
the separate **`peak-dashboard-admin`** folder (kept private, because the raw export
contains names). See that folder's README.
