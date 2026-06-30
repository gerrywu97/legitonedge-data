# Overhead-subtracted dynamic energy (R15) — Jetson standard

_Three measured energy quantities per cell. **whole-board** = sum(joules_interval) (VDD_IN rail, ~18-20 W under load); **GPU-domain** = energy_gpu_domain_j (VDD_CPU_GPU_CV compute rail, ~8-9 W under load); **dynamic** = GPU-domain − idle_W×duration (idle GPU-domain baseline: MAXN 1.568 W, throttled 0.568 W). duration ≈ sum(latency_s) (serial cell). **board-overhead share** = (whole-board − GPU-domain)/whole-board = fraction of board energy off the compute rail (fixed SoC/mem/IO/platform draw)._

| cell | regime | n | duration (s) | whole-board J (VDD_IN) | GPU-domain J | idle J | dynamic J | board-overhead share | dynamic/domain |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|
| llama_3_1_8b__jetson__math | MAXN | 200 | 7873 | 142778 | 68927 | 12345 | 56582 | 0.517 | 0.821 |
| llama_3_1_8b__jetson__reasoning | MAXN | 201 | 9707 | 176296 | 85196 | 15221 | 69975 | 0.517 | 0.821 |
| qwen_2_5_7b__jetson__math | MAXN | 200 | 7841 | 148729 | 72040 | 12295 | 59746 | 0.516 | 0.829 |
| qwen_2_5_7b__jetson__reasoning | MAXN | 201 | 8488 | 161585 | 78274 | 13310 | 64964 | 0.516 | 0.830 |
| phi_3_5_mini__jetson__math | MAXN | 200 | 3522 | 71199 | 36205 | 5522 | 30683 | 0.491 | 0.847 |
| phi_3_5_mini__jetson__reasoning | MAXN | 201 | 4314 | 87392 | 44453 | 6764 | 37689 | 0.491 | 0.848 |
| hermes3_8b__jetson__math | MAXN | 200 | 4854 | 88211 | 42647 | 7611 | 35036 | 0.517 | 0.822 |
| hermes3_8b__jetson__reasoning | MAXN | 201 | 5941 | 107900 | 52108 | 9315 | 42793 | 0.517 | 0.821 |
| llama3_groq_tooluse_8b__jetson__math | MAXN | 200 | 2499 | 44763 | 21670 | 3919 | 17751 | 0.516 | 0.819 |
| llama3_groq_tooluse_8b__jetson__reasoning | MAXN | 201 | 1853 | 33478 | 16223 | 2905 | 13317 | 0.515 | 0.821 |
| llama_3_1_8b__jetson__math | throttled | 200 | 6399 | 131396 | 64668 | 3635 | 61033 | 0.508 | 0.944 |
| llama_3_1_8b__jetson__reasoning | throttled | 201 | 7688 | 160098 | 78985 | 4367 | 74618 | 0.507 | 0.945 |
| qwen_2_5_7b__jetson__math | throttled | 200 | 8500 | 152195 | 72186 | 4828 | 67358 | 0.526 | 0.933 |
| qwen_2_5_7b__jetson__reasoning | throttled | 201 | 9204 | 165752 | 78645 | 5228 | 73418 | 0.526 | 0.934 |
| phi_3_5_mini__jetson__math | throttled | 200 | 3631 | 71335 | 35912 | 2062 | 33849 | 0.497 | 0.943 |
| phi_3_5_mini__jetson__reasoning | throttled | 201 | 4441 | 87565 | 44080 | 2523 | 41557 | 0.497 | 0.943 |
| hermes3_8b__jetson__math | throttled | 200 | 5430 | 89032 | 40990 | 3084 | 37906 | 0.540 | 0.925 |
| hermes3_8b__jetson__reasoning | throttled | 201 | 6727 | 111146 | 51517 | 3821 | 47697 | 0.536 | 0.926 |
| llama3_groq_tooluse_8b__jetson__math | throttled | 200 | 2764 | 44804 | 20658 | 1570 | 19088 | 0.539 | 0.924 |
| llama3_groq_tooluse_8b__jetson__reasoning | throttled | 201 | 2074 | 34339 | 16037 | 1178 | 14859 | 0.533 | 0.927 |

**MAXN: mean board-overhead share = 0.511** (GPU-domain is 48.9% of whole-board energy, range 0.491–0.517 over 10 cells).

**throttled: mean board-overhead share = 0.521** (GPU-domain is 47.9% of whole-board energy, range 0.497–0.540 over 10 cells).

## Interpretation
- **CORRECTION (2026-06-29):** the published cross-tier energy gap (Spark/Jetson ~0.46 per token and per correct answer, i.e. Jetson ~2.2x) is measured on the Jetson **whole-board VDD_IN** integral against Spark's GPU-domain nvidia-smi reading, the same boundary mismatch Table IV carries. An earlier version of this line wrongly stated the per-token ratio used the GPU-domain integral; `energy_per_token.py` divides `joules_interval` = whole-board VDD_IN.
- At the **matched GPU-domain rail** (Jetson VDD_CPU_GPU_CV vs Spark nvidia-smi) the Spark/Jetson per-token ratio rises to **0.91-1.01, median 0.94 (near parity)** -- see `v3-energy-per-token-railcompare-20260629.md`. Roughly **half** of the whole-board energy is fixed platform overhead (VDD_SOC + IO + the dev-board's static VDD_IN floor) off the compute rail, so the ~2x whole-board gap is mostly a dev-board artifact, not a compute-efficiency difference.
- The **dynamic** (idle-subtracted) compute energy is only modestly below the raw GPU-domain figure (idle floor is small relative to the ~8-9 W active compute draw), so subtracting idle does not materially change the per-correct/per-token energy ranking.
