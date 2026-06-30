# Empirical reliability function R(τ) from per-prompt latency

_R(τ) = Pr(latency ≤ τ) — fraction of prompts completing within τ s. Latency > τ is treated as a failure event; R(τ) is the per-cell empirical reliability at each time budget. Pre-registered SLA τ_lat = 60 s (Eq.1). Bootstrap 95% CI (B=10,000, seed 42, i.i.d. over prompts)._

| cell | tier | n | p50 (s) | p99 (s) | R(10s) | R(30s) | R(60s) | CI95 R(10s) | CI95 R(30s) | CI95 R(60s) |
|---|---|---|---|---|---|---|---|---|---|---|
| llama_3_1_8b__jetson__math | jetson | 200 | 35.98 | 66.11 | 0.0050 | 0.3500 | 0.8300 | [0.0000, 0.0150] | [0.2850, 0.4150] | [0.7750, 0.8800] |
| llama_3_1_8b__jetson__reasoning | jetson | 201 | 58.48 | 66.88 | 0.0050 | 0.3134 | 0.5174 | [0.0000, 0.0149] | [0.2488, 0.3781] | [0.4478, 0.5871] |
| qwen_2_5_7b__jetson__math | jetson | 200 | 38.32 | 57.52 | 0.0000 | 0.2850 | 0.9950 | [0.0000, 0.0000] | [0.2250, 0.3500] | [0.9850, 1.0000] |
| qwen_2_5_7b__jetson__reasoning | jetson | 201 | 49.44 | 57.99 | 0.0697 | 0.2687 | 1.0000 | [0.0348, 0.1045] | [0.2090, 0.3284] | [1.0000, 1.0000] |
| phi_3_5_mini__jetson__math | jetson | 200 | 16.05 | 30.00 | 0.1500 | 0.9900 | 1.0000 | [0.1050, 0.2000] | [0.9750, 1.0000] | [1.0000, 1.0000] |
| phi_3_5_mini__jetson__reasoning | jetson | 201 | 21.98 | 30.41 | 0.0547 | 0.7761 | 1.0000 | [0.0249, 0.0896] | [0.7164, 0.8308] | [1.0000, 1.0000] |
| llama_3_1_8b__spark__math | spark | 200 | 6.96 | 12.09 | 0.8200 | 1.0000 | 1.0000 | [0.7650, 0.8750] | [1.0000, 1.0000] | [1.0000, 1.0000] |
| llama_3_1_8b__spark__reasoning | spark | 201 | 10.22 | 12.13 | 0.4577 | 1.0000 | 1.0000 | [0.3881, 0.5274] | [1.0000, 1.0000] | [1.0000, 1.0000] |
| qwen_2_5_7b__spark__math | spark | 200 | 8.09 | 12.34 | 0.6950 | 1.0000 | 1.0000 | [0.6300, 0.7600] | [1.0000, 1.0000] | [1.0000, 1.0000] |
| qwen_2_5_7b__spark__reasoning | spark | 201 | 10.32 | 12.39 | 0.4826 | 1.0000 | 1.0000 | [0.4129, 0.5522] | [1.0000, 1.0000] | [1.0000, 1.0000] |
| phi_3_5_mini__spark__math | spark | 200 | 3.78 | 6.68 | 1.0000 | 1.0000 | 1.0000 | [1.0000, 1.0000] | [1.0000, 1.0000] | [1.0000, 1.0000] |
| phi_3_5_mini__spark__reasoning | spark | 201 | 3.87 | 6.81 | 1.0000 | 1.0000 | 1.0000 | [1.0000, 1.0000] | [1.0000, 1.0000] | [1.0000, 1.0000] |

**Jetson mean R(60s) = 0.8904** (range 0.5174–1.0000, n=6 cells)

**Spark mean R(60s) = 1.0000** (range 1.0000–1.0000, n=6 cells)

_Note: R(60s) = Pr(latency ≤ τ_lat) is the complement of the tail-exceedance probability that Eq.1 penalises. A cell with R(60s) near 1 meets the SLA on nearly all prompts; one near 0 fails it on most. Cross-tier differences in R(τ) directly quantify the substrate's effect on task-completion reliability._
