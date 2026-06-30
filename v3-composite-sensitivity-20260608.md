# Composite dimensionality, τ-anchor sensitivity, and H3 de-coupling

_Revision analyses X2 + X3 (all existing data; B=10,000 Pearson bootstraps, seed 42)._

## X2: 3-dim vs 5-dim composite — ranking flips (of 20 cells)
_(dropping throughput+output-stability → lat/energy/cal only)_

| profile | ranking flips out of 20 cells |
|---|---|
| balanced | 5 |
| latency_critical | 11 |
| energy_constrained | 7 |
| accuracy_first | 2 |

## X3a: τ-anchor sensitivity — ranking flips (5-dim, vs τ×1 baseline)
| profile | τ×0.5 flips | τ×1 (base) | τ×2 flips |
|---|---|---|---|
| balanced | 14 | 0 | 12 |
| latency_critical | 15 | 0 | 8 |
| energy_constrained | 20 | 0 | 9 |
| accuracy_first | 15 | 0 | 12 |

## X3b: H3 Pearson r — 5-dim vs 3-dim vs no-calibration composite
_(de-coupling check: removing calibration from the composite tests how much of the r≈0.5 is mechanical)_

| profile | 5-dim r (canon.) | CI95 | 3-dim r | CI95 | no-cal r | CI95 |
|---|---|:---|---|:---|---|:---|
| balanced | +0.649 | [+0.264, +0.895] | +0.710 | [+0.294, +0.925] | +0.041 | [-0.314, +0.312] |
| latency_critical | +0.513 | [+0.086, +0.824] | +0.552 | [+0.010, +0.844] | -0.005 | [-0.382, +0.298] |
| energy_constrained | +0.650 | [+0.255, +0.885] | +0.679 | [+0.258, +0.896] | +0.065 | [-0.269, +0.365] |
| accuracy_first | +0.712 | [+0.364, +0.919] | +0.747 | [+0.398, +0.933] | +0.049 | [-0.307, +0.299] |
