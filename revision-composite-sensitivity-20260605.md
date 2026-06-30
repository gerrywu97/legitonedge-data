# Composite dimensionality, τ-anchor sensitivity, and H3 de-coupling

_Revision analyses X2 + X3 (all existing data; B=10,000 Pearson bootstraps, seed 42)._

## X2: 3-dim vs 5-dim composite — ranking flips (balanced)
_(dropping throughput+output-stability → lat/energy/cal only)_

| profile | ranking flips out of 12 cells |
|---|---|
| balanced | 2 |
| latency_critical | 0 |
| energy_constrained | 0 |
| accuracy_first | 0 |

## X3a: τ-anchor sensitivity — ranking flips (5-dim, vs τ×1 baseline)
| profile | τ×0.5 flips | τ×1 (base) | τ×2 flips |
|---|---|---|---|
| balanced | 6 | 0 | 8 |
| latency_critical | 8 | 0 | 7 |
| energy_constrained | 8 | 0 | 7 |
| accuracy_first | 10 | 0 | 6 |

## X3b: H3 Pearson r — 5-dim vs 3-dim vs no-calibration composite
_(de-coupling check: removing calibration from the composite tests how much of the r≈0.5 is mechanical)_

| profile | 5-dim r (canon.) | CI95 | 3-dim r | CI95 | no-cal r | CI95 |
|---|---|:---|---|:---|---|:---|
| balanced | +0.498 | [-0.028, +0.913] | +0.499 | [-0.030, +0.915] | +0.107 | [-0.383, +0.600] |
| latency_critical | +0.259 | [-0.325, +0.789] | +0.253 | [-0.335, +0.786] | -0.006 | [-0.490, +0.526] |
| energy_constrained | +0.490 | [-0.021, +0.902] | +0.490 | [-0.024, +0.897] | +0.219 | [-0.263, +0.670] |
| accuracy_first | +0.552 | [+0.130, +0.891] | +0.581 | [+0.146, +0.903] | +0.102 | [-0.381, +0.595] |
