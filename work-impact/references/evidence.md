# Evidence and attribution

Classify each claim privately. These categories describe what a claim can support. A measured change alone does not prove its cause.

| Basis | Wording that preserves the evidence |
| --- | --- |
| Measured | Median build time fell from 12 to 4 minutes across 20 comparable builds. |
| Observed | Two developers ran builds locally. |
| Reported | Three teammates said setup was easier. |
| Inferred | Local builds may reduce time spent waiting for a shared runner. |
| Intended | We introduced local builds to reduce queue time. |

Keep the source, timeframe, population, units, and uncertainty attached to each result. Never promote a target to an outcome, a report to a measurement, or one observation to a sustained trend. Separate what shipped from adoption and subsequent effects.

- Use “I” for the person's actions and “we” or the team name for joint results. Credit collaborators. For public copy, preserve shared ownership without exposing private names.
- Use causal verbs such as “cut” only when the evidence links the action to the change. If other changes could explain the result, describe the sequence and relevant limits or omit the metric.
- Check that baselines are comparable. From 12 to 4 minutes is 8 minutes less, about 67% lower. From 2% to 3% is one percentage point higher. Avoid relative changes from zero, extrapolated annual savings, and false precision.
- When sources disagree, check periods and definitions. Ask about material discrepancies or omit the figure. Preserve dated corrections in a private record. Never average competing estimates to hide a conflict.
- Exclude unrelated metrics, invented reactions, motives, ratings, and promises. Illustrative examples in these guides are never evidence about the user.
