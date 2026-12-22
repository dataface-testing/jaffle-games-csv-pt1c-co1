# Jaffle Games — analytics extracts

Nightly CSV extracts for Jaffle Games, a ~180-person studio shipping and
operating live-service games across an eight-title portfolio on six
storefronts (Steam, PlayStation, Xbox, Switch, iOS, Android). Revenue comes
from premium unit sales, in-app purchases, and season passes.

`data/` holds one CSV per source table; `data/README.md` is the data
dictionary. History runs 2025-08-01 to 2026-08-05.

Reports leadership keeps asking for:

- monthly active players and net revenue by title
- studio revenue by stream (premium, IAP, season pass) by month
- payer concentration (how much of IAP revenue the top players account for)
- retention by acquisition channel (organic vs paid social)
- release health: crash rate and engagement around each release

## dbt Charts

Leadership boards are defined in `charts/` and published to the
[pt1c-02co1 / jaffle-games-csv-pt1c-co1 project](https://dbtcharts.com/pt1c-02co1/jaffle-games-csv-pt1c-co1/).
They read the CSV extracts in `data/` directly.

- `monthly-performance.yml` — monthly active players and net revenue by title
- `revenue-by-stream.yml` — monthly net revenue by transaction stream
- `iap-payer-concentration.yml` — IAP revenue share from top payers by title
- `acquisition-retention.yml` — day 7 retention by acquisition channel
- `release-health.yml` — crash rate and median session duration around releases
