# Energy per output token, by tier (standard MAXN; de-confounds energy from accuracy)

_sum(joules_interval) / sum(output_tokens) over the standard MAXN run; tool-use excluded. Contrast with energy-per-correct (Table IV), which divides by *correct* answers and so folds in accuracy._

| model `.` workload | Jetson J/tok | Spark J/tok | ratio (Spark/Jetson) |
|---|--:|--:|--:|
| llama_3_1_8b `.` math | 2.313 | 1.022 | 0.44 |
| llama_3_1_8b `.` reasoning | 2.350 | 1.043 | 0.44 |
| qwen_2_5_7b `.` math | 2.128 | 0.991 | 0.47 |
| qwen_2_5_7b `.` reasoning | 2.143 | 0.991 | 0.46 |
| phi_3_5_mini `.` math | 1.165 | 0.583 | 0.50 |
| phi_3_5_mini `.` reasoning | 1.192 | 0.598 | 0.50 |

**Spark/Jetson J/token ratio: median 0.46, range 0.44-0.50** (compare the energy-per-correct ratio range 0.39-0.69, median 0.46, whose 0.69 outlier was an accuracy effect).
