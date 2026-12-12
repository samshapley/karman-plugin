---
name: check-interstellar
description: Check whether a comet or asteroid is on an orbit unbound from the Sun (a possible interstellar visitor) with Karman's own short-arc fit and JPL's orbit, and say how sure that is. Use when the user asks about a new hyperbolic object, an MPEC, a JPL Scout or NEOCP object, or whether something is interstellar.
---

# Check an interstellar candidate

1. `check_interstellar` with the MPC designation (`C/2025 N1`, or `1I`, `2I`, `3I`).
   - The hosted server answers for objects with an MPC designation that Karman's watch has seen, and for 1I, 2I
     and 3I, from the fast lane's stored fit or JPL's orbit. For any other object it says it has not checked it:
     report that rather than guessing.
   - A fresh fit of Karman's own (`refit: true`) needs the local server (`karman mcp`) and takes minutes.
2. Read the tier:

   | Tier | Means |
   |---|---|
   | background | e below 1.05, or slow. Oort-cloud comets cross e = 1 through outgassing and planetary pushes. |
   | watch | Most fitted orbits are hyperbolic, but a bound orbit still fits. |
   | strong | A bound orbit fits worse by Δχ² ≥ 9, and e ≥ 1.2 or v∞ > 10 km/s at 3σ. |
   | confirmed | MPC-designated or two or more nights, v∞ ≥ 3 km/s at 3σ, and unbound at 5σ. |

3. Report:
   - e ± σ, v∞ and its 3σ lower bound, the arc (days, nights, positions) and the tier;
   - when and where the object can be seen next (`observability`).

4. `get_watch_status` and `list_alerts` show what the always-on watch has seen.

## Rules

- NEOCP temporary designations and their orbits are the MPC's: do not republish them.
- Discoveries go to the MPC through the surveys. Karman reports to no one.
- Credit discoverers by name, using the MPEC or JPL `fullname`.
