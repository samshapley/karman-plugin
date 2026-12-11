---
name: check-interstellar
description: Check whether a comet or asteroid is on an orbit unbound from the Sun (a possible interstellar visitor), using JPL's orbit and Karman's tiers, and say how sure that is. Use when the user asks about a new hyperbolic comet, an MPEC, or whether something is interstellar.
---

# Check an interstellar candidate

1. Call `check_interstellar` with the MPC designation (for example `C/2025 N1`, or `1I`, `2I`, `3I`).
   - It answers for objects with an MPC designation that Karman's watch has seen, and for 1I, 2I and 3I.
   - For any other object it says it has not checked it. Report that rather than guessing.
2. Read the tier:

   | Tier | Means |
   |---|---|
   | background | Eccentricity below 1.05, or slow. Comets from the Oort cloud cross e = 1 through outgassing and pushes from the planets. |
   | watch | Most fitted orbits are hyperbolic, but a bound orbit still fits. |
   | strong | A bound orbit fits clearly worse, and the object is fast. |
   | confirmed | Unbound at 5σ on an MPC-designated orbit or a multi-night arc, with excess speed of at least 3 km/s. |

3. Report the eccentricity e with its uncertainty, the excess speed v∞, the tier and the reasons it gives.
4. `get_watchlist`, `watch_status` and `latest_alerts` show what Karman's watch has seen.

## Rules

- Karman reports nothing to anyone. New objects reach the Minor Planet Center through the surveys that find them.
- Credit discoverers by name, as the MPC or JPL gives it.
