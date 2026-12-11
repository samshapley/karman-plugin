---
name: explain-object
description: Explain why Karman labels one asteroid or comet the way it does (gravity, Yarkovsky, radiation pressure, low density or outgassing, outgassing, impulse or data problem), with the evidence, the false-alarm probability and how it compares with JPL. Use when the user names an object and asks what is going on with it.
---

# Explain one object

1. Call `search_objects` with the user's name or designation.
   - Several hits: ask which one.
   - No hits: say Karman has not analysed it.
2. Call `get_object_anomaly` for the verdict, then `explain_cause` for the reasoning, rung by rung.
3. If the user wants to see the fit, `get_object_residuals` gives the residuals to plot.
4. Answer in this order:
   - the label and rung;
   - the evidence (ΔBIC over gravity alone; 10 is strong);
   - the false-alarm probability;
   - JPL's own non-gravitational parameters, if it has any (compare signs and orders of magnitude only);
   - the next check `explain_cause` suggests.

Keep to what the tools return. A label is the most likely cause on this evidence, not an identification.
"Unexplained" objects are only ever a count: if a tool says an object is withheld, say so and stop.
