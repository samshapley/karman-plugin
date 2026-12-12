---
name: karman
description: Query Karman, a monitor for small Solar System bodies whose motion gravity does not explain (non-gravitational accelerations, interstellar visitors). Use when the user asks which asteroids or comets move anomalously, why an object got its label, how the evidence compares with JPL, what the watch has seen lately, or how the method was validated.
---

# Using Karman

Karman fits the orbit of a small body to public astrometry with gravity alone and against every ordinary
non-gravitational cause, then labels the most likely one on a ladder that demands more evidence the stranger the
cause. Its expected finds are dark comets, spent rocket stages and data errors.

## Tools (MCP server `karman`)

| To do this | Call |
|---|---|
| Bodies by status (candidate, confirmed, explained, refuted, inconclusive) | `list_bodies` (filter with `status`, `cause`) |
| See what is flagged, strongest first | `list_anomalies` (filter with `cause`, `min_rung`) |
| Find an object by name or designation | `search_bodies` |
| Everything about one object | `get_body`, then `explain_body` |
| The residuals behind a plot | `get_residuals` |
| New findings (flagged here, gravity-only at JPL) | `list_new_candidates` |
| How well it works | `get_validation` |
| Interstellar visitors and the always-on watch | `check_interstellar`, `get_watch_status`, `get_watchlist`, `list_alerts`, `subscribe_alerts` (feed links for a filter; pull-based) |
| Sealed forecasts (hashes and timestamp proofs) | `sealed_forecasts` (local) |
| How it works | `get_method` |

The hosted server is read-only. The local one (`karman-local`) adds `analyse_body`, `run_watch_cycle`, `check_interstellar`, `get_watchlist`, `sealed_forecasts`,
`get_null_calibration` and `list_runs`; those contact the Minor Planet Center and JPL to download data.

## Reading the answers

- **Evidence** is ΔBIC over gravity alone: 10 is strong. Each cause has its own bar (Yarkovsky 10, artificial or
  outgassing 20, impulse 30).
- **False-alarm probability** is how often gravity alone, with that object's own observing history and noise,
  produces evidence that strong. It does not cover slow station-level systematics; the data-check rung does.
- **Rungs**: 1 gravity suffices, 2 data problem, 3 Yarkovsky, 4 radiation pressure, 5 low density or artificial,
  6 outgassing, 7 impulse.
- JPL's own parameters are shown for comparison and are never read by the detector. JPL may use a different
  distance law, so compare signs and orders of magnitude.

## Rules to keep

1. Quote `status` and `limits` with any figure you report.
2. A label is the most likely cause on this evidence, not an identification.
3. "Unexplained" objects are only ever a count. Do not try to identify them, and never describe a candidate as more
   than a candidate needing checks.
4. Nothing is reported to the Minor Planet Center, JPL or anyone else, and you should not offer to.
