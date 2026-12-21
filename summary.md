# Reproducibility summary, 2026-12-21

Every figure quoted in a shipped project's README and findings memo, re-measured on a fresh pull of its sources by the project's own notebook. Same bytes must give the same number; different bytes are publisher drift and are read under the contract in `ci/policy.yml`.

| Project | Listed | Reproduced | Drift | Outside band | Failed | Not run | Not reproducible | Sources | Report |
|---|---:|---:|---:|---:|---:|---:|---:|---|---|
| 01: Seller Risk Scoring | 56 | 56 | 0 | 0 | 0 | 0 | 0 | olist_kaggle unchanged | [2026-12-21](01-seller-risk/2026-12-21.md) |
| 02: Funnel and Retention | 22 | 22 | 0 | 0 | 0 | 0 | 0 | cosmetics_kaggle unchanged | [2026-12-21](02-funnel-retention/2026-12-21.md) |
| 03: Defence Procurement Intelligence | 337 | 89 | 185 | 60 | 0 | 0 | 3 | canadabuys_history changed | [2026-12-21](03-defence-procurement/2026-12-21.md) |
| 04: Wind Repowering Uplift | 220 | 31 | 0 | 0 | 0 | 184 | 5 | uswtdb_current unchanged; uswtdb_2018_archive changed; eia923_closed missing; eia923_provisional missing | [2026-12-21](04-wind-repowering/2026-12-21.md) |
| 06: Ontario Demand Forecast | 284 | 277 | 6 | 0 | 0 | 0 | 1 | ieso_demand_closed unchanged; ieso_demand_current changed; ieso_zonal_closed unchanged; ieso_zonal_current changed | [2026-12-21](06-ontario-demand-forecast/2026-12-21.md) |
| 05-additive-trade | excluded | | | | | | | In build in a parallel session and not yet committed. Its backfill is eight StatCan CIMT packages, about 3.1 GB of zips over 1988 to 2026, which does not fit a scheduled runner. To be revisited when it ships; a cached Parquet artifact keyed on its run log is the likely route.
 | |

Badge: 475 of 919 on 2026-12-21, 251 drifted (red).

**04: Wind Repowering Uplift failed.** The notebook stopped, and no source changed in a way the contract expects, so the stop is the notebook's own.
