# Mundial 2026 — Live World Cup Dashboard

**A live dashboard for the FIFA World Cup 2026 (Canada · Mexico · USA): scores, tables, bracket, stats and xG, with no server and no build step.**

🔗 **Live site:** https://icerstop.github.io/mundial2026/

The interface is in Polish.

## Features

- **Live scores:** match results refresh from ESPN every 30 seconds, and Firebase pushes new data to open browsers.
- **Group tables:** standings computed in the browser from match results, with third-place ranking.
- **Knockout bracket:** from the round of 32 to the final, with possible opponents resolved from the group tables.
- **Match details:** lineups, key events, team statistics and goal types.
- **Team pages:** rosters, results and a comparison of team statistics.
- **Tournament stats:** top scorers and assist leaders, records and insights.
- **Expected goals (xG):** team xG built from ESPN's expected-goals data for each match.
- **Stadiums:** an interactive map of North America (Natural Earth) with all 16 venues.

## Architecture

```
ESPN Public API ──► scraper (Node, GitHub Actions cron) ──► data/matches.json  ─┐
                                                       └──► Firebase Realtime DB ─┼──► static frontend
ESPN Public API ───────────────── live scores every 30 s ─────────────────────────┘   (GitHub Pages)
```

- **Frontend:** vanilla HTML, CSS and JavaScript ES modules, with no framework and no bundler. The code is split into `js/domain` (pure, tested logic), `js/features` (views) and `js/services` (data access).
- **Scraper:** `scraper/` fetches the scoreboard and match summaries from ESPN. It runs on a schedule derived from kick-off times, so it is active only around matches.
- **Data contract:** the scraper output, the Firebase payload and the client all share one schema. Contract tests in `test/` check it before every data update.
- **Gotcha:** ESPN groups matches by US Eastern date, not UTC, so the scraper scans the whole date range. Without this, late-night results went missing.

More detail is in [`docs/architecture.md`](docs/architecture.md) and [`docs/module-layout.md`](docs/module-layout.md).

## Run locally

```bash
npx serve .          # or any static file server, then open http://localhost:3000
npm test             # contract and domain tests (Node's built-in test runner)
node scraper.js      # refresh data/matches.json from ESPN
```

## Tech stack

JavaScript (ES modules) · HTML/CSS · Node.js · GitHub Actions · GitHub Pages · Firebase Realtime Database · ESPN Public API · Natural Earth
