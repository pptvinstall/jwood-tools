# JWood Tools

One GitHub Pages site for JWood's static browser calculators.

**Live site:** https://pptvinstall.github.io/jwood-tools/

| Path | Tool | What it does |
| --- | --- | --- |
| [`wealthscope/`](wealthscope/) | WealthScope | Investment, tax, fee, inflation, withdrawal and annuity projections. |
| [`winnerscut/`](winnerscut/) | Winner's Cut | Lottery jackpot take-home calculator and target-net-to-jackpot reverse calculator. |
| [`lotto-tool/`](lotto-tool/) | Georgia Lottery Hub | Phone-friendly lottery app for Powerball, Mega Millions, Cash4Life and Georgia Fantasy 5. |

## Origin

Consolidated on 2026-12-22 from three standalone repositories (`wealthscope`, `winnerscut`, `lotto-tool`), using each repo's latest `main` after its December 2026 cleanup PR was merged. The individual repositories remain available in read-only/archived form for their git history.

Each tool is copied unchanged into its own folder, so relative asset paths keep working. The root `index.html` is the shared landing page.

## Run locally

The tools are plain static files. From this folder:

```powershell
python -m http.server 8080
```

Then open http://localhost:8080/. (The Georgia Lottery Hub needs a Cloudflare Worker URL for live draw data; set it in the app's **Setup API** panel.)

## Updating a tool

Replace its files in the matching folder. For `wealthscope`, bump the `?v=` query strings in `index.html` when changing assets. For `lotto-tool`, bump `CACHE_NAME` in `lotto-tool/sw.js` so installed phones pick up the update.

## Notes

- No accounts, analytics, or build step.
- Everything is an estimate for planning, not tax or financial advice. Lottery draws are random and "smart picks" do not raise the odds.
