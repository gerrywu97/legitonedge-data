# H3 — capability vs 5-dim reliability composite (profile=balanced)

Cross-tier, **12 cells** (3 models x 2 workloads x 2 tiers; tooluse excluded).
**Pearson r = +0.498**  CI95 [-0.028, +0.913]  (pre-registered threshold r < 0.5 -> INCONCLUSIVE (CI-upper >= 0.5)).
_5-dim: latency/throughput/energy/d at standard scale; r=1-ECE at mega-quick (disclosed scale-mix). Spark d=0 (no throttled regime — active-cooled)._

| cell | tier | capability | reliability | ECE | d | LEGIT card |
|---|---|--:|--:|--:|--:|--:|
| llama_3_1_8b__jetson__math | jetson | 0.360 | 0.571 | 0.718 | 0.050 | 17.7 |
| llama_3_1_8b__jetson__reasoning | jetson | 0.328 | 0.600 | 0.464 | 0.010 | 14.6 |
| phi_3_5_mini__jetson__math | jetson | 0.230 | 0.329 | 0.992 | 0.000 | 15.1 |
| phi_3_5_mini__jetson__reasoning | jetson | 0.478 | 0.760 | 0.561 | 0.000 | 33.8 |
| qwen_2_5_7b__jetson__math | jetson | 0.285 | 0.574 | 0.656 | 0.000 | 13.7 |
| qwen_2_5_7b__jetson__reasoning | jetson | 0.443 | 0.746 | 0.179 | 0.000 | 24.7 |
| llama_3_1_8b__spark__math | spark | 0.345 | 0.662 | 0.817 | 0.000 | 26.0 |
| llama_3_1_8b__spark__reasoning | spark | 0.368 | 0.822 | 0.436 | 0.000 | 27.3 |
| phi_3_5_mini__spark__math | spark | 0.170 | 0.778 | 0.589 | 0.000 | 12.8 |
| phi_3_5_mini__spark__reasoning | spark | 0.418 | 0.824 | 0.546 | 0.000 | 33.4 |
| qwen_2_5_7b__spark__math | spark | 0.290 | 0.753 | 0.614 | 0.000 | 21.1 |
| qwen_2_5_7b__spark__reasoning | spark | 0.473 | 0.863 | 0.335 | 0.000 | 36.0 |
