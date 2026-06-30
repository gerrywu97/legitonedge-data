# H3 robustness: single-scale (mega-quick level metrics) recompute

_Referee scale-mix check. Canonical = lat/thr/energy@standard + calibration@mega-quick. Here lat/thr/energy are re-sourced from the v2 mega-quick summaries, so all composite level-metrics share the mega-quick scale; output-stability d and capability are held at their canonical standard values. Pearson r over the 12 cross-tier cells, B=10,000, seed 42._

| profile | r (single-scale all-mq) | CI95 | canonical r | |Delta r| |
|---|--:|:--:|--:|--:|
| balanced | +0.336 | [-0.151, +0.863] | +0.498 | 0.162 |
| latency_critical | +0.181 | [-0.291, +0.761] | +0.259 | 0.078 |
| energy_constrained | +0.388 | [-0.131, +0.888] | +0.490 | 0.102 |
| accuracy_first | +0.466 | [-0.011, +0.858] | +0.552 | 0.086 |

**Balanced-profile composite (single-scale all-mega-quick), per cell:**

| cell | tier | capability | reliability |
|---|---|--:|--:|
| llama_3_1_8b__jetson__math | jetson | 0.360 | 0.168 |
| llama_3_1_8b__jetson__reasoning | jetson | 0.328 | 0.618 |
| phi_3_5_mini__jetson__math | jetson | 0.230 | 0.295 |
| phi_3_5_mini__jetson__reasoning | jetson | 0.478 | 0.725 |
| qwen_2_5_7b__jetson__math | jetson | 0.285 | 0.541 |
| qwen_2_5_7b__jetson__reasoning | jetson | 0.443 | 0.749 |
| llama_3_1_8b__spark__math | spark | 0.345 | 0.648 |
| llama_3_1_8b__spark__reasoning | spark | 0.368 | 0.813 |
| phi_3_5_mini__spark__math | spark | 0.170 | 0.780 |
| phi_3_5_mini__spark__reasoning | spark | 0.418 | 0.819 |
| qwen_2_5_7b__spark__math | spark | 0.290 | 0.741 |
| qwen_2_5_7b__spark__reasoning | spark | 0.473 | 0.864 |

**Ordering check (the paper's balanced-profile claim):**
- phi_3_5_mini__spark__math: capability 0.170, reliability 0.780
- phi_3_5_mini__jetson__math: capability 0.230, reliability 0.295
- llama_3_1_8b__jetson__math: capability 0.360, reliability 0.168
