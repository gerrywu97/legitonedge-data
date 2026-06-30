# H3 + 3-dim systems reliability composite {latency, throughput, energy}

_Calibration and output-stability are reported as separate axes and EXCLUDED from the composite. Composite = scenario-weighted geometric mean of the three systems dimension scores. Standard MAXN summaries, cross-tier._

Cross-tier, **20 cells** (5 models x 2 workloads x 2 tiers).

## Capability vs systems composite (Pearson r, B=10,000 bootstrap)
- **balanced**: r = +0.030  CI95 [-0.325, +0.329]  (orthogonal (CI upper < 0.5))
- **latency_critical**: r = -0.010  CI95 [-0.377, +0.315]  (orthogonal (CI upper < 0.5))
- **energy_constrained**: r = +0.056  CI95 [-0.286, +0.360]  (orthogonal (CI upper < 0.5))

| cell | tier | capability | s_lat | s_thr | s_ener | balanced | latency_critical | energy_constrained |
|---|---|--:|--:|--:|--:|--:|--:|--:|
| hermes3_8b__jetson__math | jetson | 0.295 | 0.454 | 1.000 | 0.626 | 0.657 | 0.567 | 0.645 |
| hermes3_8b__jetson__reasoning | jetson | 0.398 | 0.570 | 1.000 | 0.663 | 0.723 | 0.657 | 0.698 |
| llama3_groq_tooluse_8b__jetson__math | jetson | 0.150 | 0.667 | 1.000 | 0.627 | 0.748 | 0.714 | 0.697 |
| llama3_groq_tooluse_8b__jetson__reasoning | jetson | 0.279 | 0.759 | 0.952 | 0.851 | 0.850 | 0.812 | 0.850 |
| llama_3_1_8b__jetson__math | jetson | 0.360 | 0.450 | 1.000 | 0.504 | 0.610 | 0.540 | 0.565 |
| llama_3_1_8b__jetson__reasoning | jetson | 0.328 | 0.443 | 1.000 | 0.332 | 0.528 | 0.492 | 0.439 |
| phi_3_5_mini__jetson__math | jetson | 0.230 | 0.750 | 1.000 | 0.613 | 0.772 | 0.763 | 0.704 |
| phi_3_5_mini__jetson__reasoning | jetson | 0.478 | 0.747 | 1.000 | 0.772 | 0.832 | 0.797 | 0.808 |
| qwen_2_5_7b__jetson__math | jetson | 0.285 | 0.522 | 1.000 | 0.348 | 0.566 | 0.548 | 0.466 |
| qwen_2_5_7b__jetson__reasoning | jetson | 0.443 | 0.516 | 1.000 | 0.546 | 0.656 | 0.596 | 0.609 |
| hermes3_8b__spark__math | spark | 0.285 | 0.909 | 1.000 | 0.822 | 0.907 | 0.908 | 0.872 |
| hermes3_8b__spark__reasoning | spark | 0.353 | 0.906 | 1.000 | 0.825 | 0.907 | 0.907 | 0.874 |
| llama3_groq_tooluse_8b__spark__math | spark | 0.150 | 0.936 | 1.000 | 0.827 | 0.918 | 0.925 | 0.881 |
| llama3_groq_tooluse_8b__spark__reasoning | spark | 0.294 | 0.950 | 0.000 | 0.933 | 0.010 | 0.060 | 0.060 |
| llama_3_1_8b__spark__math | spark | 0.345 | 0.891 | 1.000 | 0.773 | 0.883 | 0.886 | 0.838 |
| llama_3_1_8b__spark__reasoning | spark | 0.368 | 0.890 | 0.990 | 0.734 | 0.865 | 0.875 | 0.810 |
| phi_3_5_mini__spark__math | spark | 0.170 | 0.941 | 1.000 | 0.728 | 0.881 | 0.905 | 0.816 |
| phi_3_5_mini__spark__reasoning | spark | 0.418 | 0.940 | 1.000 | 0.881 | 0.939 | 0.939 | 0.916 |
| qwen_2_5_7b__spark__math | spark | 0.290 | 0.903 | 1.000 | 0.698 | 0.857 | 0.875 | 0.790 |
| qwen_2_5_7b__spark__reasoning | spark | 0.473 | 0.903 | 0.988 | 0.801 | 0.894 | 0.897 | 0.856 |
