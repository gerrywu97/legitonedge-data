# Energy per output token at MATCHED measurement boundaries, by tier (standard MAXN)

_Corrects the boundary mismatch in `v3-energy-per-token-20260608.md`: that table divided the Jetson WHOLE-BOARD rail by tokens while the Spark figure is already GPU-domain. Here the **GPU-domain** columns put both tiers on the compute rail (Jetson `energy_gpu_domain_j` = VDD_CPU_GPU_CV; Spark `joules_interval` = nvidia-smi `power.draw`). The Jetson rail combines CPU+GPU+CV, so true GPU-only Jetson energy is bounded ABOVE by these numbers (the real gap is no wider than shown). `ratio` = Spark/Jetson; <1 means Spark draws less._

| model `.` workload | Jetson WB J/tok | Jetson GPU-dom J/tok | Spark GPU J/tok | ratio WHOLE-BOARD | ratio GPU-DOMAIN |
|---|--:|--:|--:|--:|--:|
| llama_3_1_8b `.` math | 2.317 | 1.119 | 1.020 | 0.44 | 0.91 |
| llama_3_1_8b `.` reasoning | 2.344 | 1.133 | 1.061 | 0.45 | 0.94 |
| qwen_2_5_7b `.` math | 2.126 | 1.030 | 0.995 | 0.47 | 0.97 |
| qwen_2_5_7b `.` reasoning | 2.143 | 1.038 | 1.009 | 0.47 | 0.97 |
| phi_3_5_mini `.` math | 1.165 | 0.592 | 0.599 | 0.51 | 1.01 |
| phi_3_5_mini `.` reasoning | 1.192 | 0.606 | 0.610 | 0.51 | 1.01 |
| hermes3_8b `.` math | 2.299 | 1.111 | 1.046 | 0.46 | 0.94 |
| hermes3_8b `.` reasoning | 2.357 | 1.138 | 1.061 | 0.45 | 0.93 |
| llama3_groq_tooluse_8b `.` math | 2.301 | 1.114 | 1.056 | 0.46 | 0.95 |
| llama3_groq_tooluse_8b `.` reasoning | 2.418 | 1.172 | 1.103 | 0.46 | 0.94 |

**Whole-board ratio (published): median 0.46, range 0.44-0.51** -- Jetson dev-board draws ~2x Spark.

**GPU-domain ratio (matched boundary): median 0.94, range 0.91-1.01** -- at the compute rail the two tiers are near parity; the ~2x whole-board gap is dominated by the Orin Nano dev board's fixed platform overhead (~half of whole-board energy), which a deployed module would not carry.
