---
name: explain-object
description: Explain why Karman labels one asteroid or comet the way it does (gravity, Yarkovsky, radiation pressure, outgassing, artificial, impulse or data problem), with the evidence, the false-alarm probability and how it compares with JPL. Use when the user names an object and asks what is going on with it.
---

# Explain one object

1. `search_bodies` with the user's name or designation. Several hits: ask which. No hits: offer
   `analyse_body` (local server only; it downloads from the MPC and JPL and takes a minute or more).
2. `get_body` for the verdict. Then `explain_body` for the reasoning, rung by rung.
3. If the user wants to see it, `get_residuals` gives the residuals to plot.
4. Answer in this order:
   - the label and rung;
   - the evidence (ΔBIC over gravity alone; 10 is strong);
   - the false-alarm probability;
   - JPL's own non-gravitational parameters, if it has any (compare signs and orders of magnitude only);
   - the next check `explain_body` suggests.

Keep to what the tools return. A label is the most likely cause on this evidence, not an identification.
Candidates under review are counted, never named. If a tool says an object is withheld, say so and stop.
