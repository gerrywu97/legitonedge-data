# Empirical reliability function R(τ) from per-prompt latency

_R(τ) = Pr(latency ≤ τ) — fraction of prompts completing within τ s. Latency > τ is treated as a failure event; R(τ) is the per-cell empirical reliability at each time budget. Pre-registered SLA τ_lat = 60 s (Eq.1). Bootstrap 95% CI (B=10,000, seed 42, i.i.d. over prompts)._

| cell | tier | n | p50 (s) | p99 (s) | R(10s) | R(30s) | R(60s) | CI95 R(10s) | CI95 R(30s) | CI95 R(60s) |
|---|---|---|---|---|---|---|---|---|---|---|
| llama_3_1_8b__jetson__math | jetson | 200 | 35.98 | 66.01 | 0.0050 | 0.3450 | 0.8250 | [0.0000, 0.0150] | [0.2800, 0.4100] | [0.7700, 0.8750] |
| llama_3_1_8b__jetson__reasoning | jetson | 201 | 58.47 | 66.80 | 0.0050 | 0.3085 | 0.5174 | [0.0000, 0.0149] | [0.2438, 0.3731] | [0.4478, 0.5871] |
| qwen_2_5_7b__jetson__math | jetson | 200 | 38.18 | 57.37 | 0.0000 | 0.2850 | 0.9950 | [0.0000, 0.0000] | [0.2250, 0.3500] | [0.9850, 1.0000] |
| qwen_2_5_7b__jetson__reasoning | jetson | 201 | 49.49 | 58.03 | 0.0697 | 0.2687 | 1.0000 | [0.0348, 0.1045] | [0.2090, 0.3284] | [1.0000, 1.0000] |
| phi_3_5_mini__jetson__math | jetson | 200 | 16.04 | 29.96 | 0.1500 | 0.9900 | 1.0000 | [0.1050, 0.2000] | [0.9750, 1.0000] | [1.0000, 1.0000] |
| phi_3_5_mini__jetson__reasoning | jetson | 201 | 21.95 | 30.39 | 0.0547 | 0.7811 | 1.0000 | [0.0249, 0.0896] | [0.7214, 0.8358] | [1.0000, 1.0000] |
| hermes3_8b__jetson__math | jetson | 200 | 22.42 | 65.54 | 0.0850 | 0.7400 | 0.9800 | [0.0500, 0.1250] | [0.6800, 0.8000] | [0.9600, 0.9950] |
| hermes3_8b__jetson__reasoning | jetson | 201 | 29.37 | 51.65 | 0.0149 | 0.5373 | 0.9950 | [0.0000, 0.0348] | [0.4677, 0.6070] | [0.9851, 1.0000] |
| llama3_groq_tooluse_8b__jetson__math | jetson | 200 | 10.28 | 39.98 | 0.4750 | 0.9750 | 0.9900 | [0.4050, 0.5450] | [0.9500, 0.9950] | [0.9750, 1.0000] |
| llama3_groq_tooluse_8b__jetson__reasoning | jetson | 201 | 7.27 | 28.93 | 0.6567 | 0.9900 | 1.0000 | [0.5920, 0.7214] | [0.9751, 1.0000] | [1.0000, 1.0000] |
| llama_3_1_8b__spark__math | spark | 200 | 7.62 | 13.08 | 0.7600 | 1.0000 | 1.0000 | [0.7000, 0.8200] | [1.0000, 1.0000] | [1.0000, 1.0000] |
| llama_3_1_8b__spark__reasoning | spark | 201 | 11.11 | 13.14 | 0.4229 | 1.0000 | 1.0000 | [0.3532, 0.4876] | [1.0000, 1.0000] | [1.0000, 1.0000] |
| qwen_2_5_7b__spark__math | spark | 200 | 7.64 | 11.63 | 0.7250 | 1.0000 | 1.0000 | [0.6600, 0.7850] | [1.0000, 1.0000] | [1.0000, 1.0000] |
| qwen_2_5_7b__spark__reasoning | spark | 201 | 9.71 | 11.67 | 0.5174 | 1.0000 | 1.0000 | [0.4478, 0.5871] | [1.0000, 1.0000] | [1.0000, 1.0000] |
| phi_3_5_mini__spark__math | spark | 200 | 4.02 | 7.10 | 1.0000 | 1.0000 | 1.0000 | [1.0000, 1.0000] | [1.0000, 1.0000] | [1.0000, 1.0000] |
| phi_3_5_mini__spark__reasoning | spark | 201 | 4.12 | 7.25 | 1.0000 | 1.0000 | 1.0000 | [1.0000, 1.0000] | [1.0000, 1.0000] | [1.0000, 1.0000] |
| hermes3_8b__spark__math | spark | 200 | 4.41 | 10.87 | 0.9850 | 1.0000 | 1.0000 | [0.9650, 1.0000] | [1.0000, 1.0000] | [1.0000, 1.0000] |
| hermes3_8b__spark__reasoning | spark | 201 | 5.34 | 11.34 | 0.9652 | 1.0000 | 1.0000 | [0.9353, 0.9900] | [1.0000, 1.0000] | [1.0000, 1.0000] |
| llama3_groq_tooluse_8b__spark__math | spark | 200 | 2.17 | 7.67 | 0.9950 | 1.0000 | 1.0000 | [0.9850, 1.0000] | [1.0000, 1.0000] | [1.0000, 1.0000] |
| llama3_groq_tooluse_8b__spark__reasoning | spark | 201 | 1.49 | 6.01 | 1.0000 | 1.0000 | 1.0000 | [1.0000, 1.0000] | [1.0000, 1.0000] | [1.0000, 1.0000] |

**Jetson mean R(60s) = 0.9302** (range 0.5174–1.0000, n=10 cells)

**Spark mean R(60s) = 1.0000** (range 1.0000–1.0000, n=10 cells)

_Note: R(60s) = Pr(latency ≤ τ_lat) is the complement of the tail-exceedance probability that Eq.1 penalises. A cell with R(60s) near 1 meets the SLA on nearly all prompts; one near 0 fails it on most. Cross-tier differences in R(τ) directly quantify the substrate's effect on task-completion reliability._
