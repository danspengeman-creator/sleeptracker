# Sleep Journal

A sleep-quality tracking app built for Michelle: an easy calendar to mark poor sleep nights and log daytime factors (stress, eating, and others) that might explain it, with hours slept as an optional metric. Pulls in cycle data and moon phase as additional factors.

## How it's built

- `index.html` — the whole app (calendar, daily log, daytime factors, Insights charts)
- Installable as a PWA (`manifest.json` plus app icons)
- Data syncs to a Google Sheet via a Google Apps Script web app
- Designed to feel premium: dark mode, last-synced time, a gentle log nudge, a welcome tour, and accessibility work
- Hosted on GitHub Pages at `https://danspengeman-creator.github.io/sleeptracker/`

## Making changes

Edit `index.html` and push to `main` for frontend changes. Changes to data syncing require updating the Apps Script project (`Code.gs`) and then updating the `SCRIPT_URL` constant in `index.html` to match the new deployment.
