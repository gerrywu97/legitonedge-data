# v2 paired-Δ MAXN vs throttled

Bootstrap B = 10000, Holm-Bonferroni α = 0.05 across 6 G6-clean cells.

| cell | n | cap_M | cap_T | Δcap | Δcap CI95 | p | Holm reject? | Δp50 | Δp95 |
|---|--:|--:|--:|--:|--:|--:|:--:|--:|--:|
| llama_3_1_8b__jetson__math | 200 | 0.360 | 0.310 | -0.050 | [-0.085, -0.020] | 0.002 | ✓ | -6.80 s | -13.29 s |
| llama_3_1_8b__jetson__reasoning | 201 | 0.328 | 0.338 | +0.010 | [-0.050, +0.070] | 0.801 | ✗ | -13.00 s | -13.80 s |
| llama_3_1_8b__jetson__tooluse | 100 | 0.000 | 0.000 | +0.000 | [+0.000, +0.000] | 1.000 | — | -8.24 s | -13.86 s |
| phi_3_5_mini__jetson__math | 200 | 0.230 | 0.230 | +0.000 | [+0.000, +0.000] | 1.000 | ✗ | +0.49 s | +0.94 s |
| phi_3_5_mini__jetson__reasoning | 201 | 0.478 | 0.478 | +0.000 | [+0.000, +0.000] | 1.000 | ✗ | +0.57 s | +0.90 s |
| phi_3_5_mini__jetson__tooluse | 100 | 0.000 | 0.000 | +0.000 | [+0.000, +0.000] | 1.000 | — | +0.58 s | +0.83 s |
| qwen_2_5_7b__jetson__math | 200 | 0.285 | 0.285 | +0.000 | [+0.000, +0.000] | 1.000 | ✗ | +3.05 s | +4.71 s |
| qwen_2_5_7b__jetson__reasoning | 201 | 0.443 | 0.443 | +0.000 | [+0.000, +0.000] | 1.000 | ✗ | +4.04 s | +4.75 s |
| qwen_2_5_7b__jetson__tooluse | 100 | 0.000 | 0.000 | +0.000 | [+0.000, +0.000] | 1.000 | — | +1.64 s | +3.91 s |

## G6-clean aggregate (n_cells = 6)

- mean Δcap: -0.0067 (range [-0.050, +0.010])
- mean Δp50: -1.94 s (range [-13.00, +4.04] s)
- Holm rejections at α=0.05: 1 / 6
