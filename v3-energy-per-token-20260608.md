# Energy per output token, by tier (standard MAXN; de-confounds energy from accuracy)

_sum(joules_interval) / sum(output_tokens) over the standard MAXN run; tool-use excluded. Contrast with energy-per-correct (Table IV), which divides by *correct* answers and so folds in accuracy._

| model `.` workload | Jetson J/tok | Spark J/tok | ratio (Spark/Jetson) |
|---|--:|--:|--:|
| llama_3_1_8b `.` math | 2.317 | 1.020 | 0.44 |
| llama_3_1_8b `.` reasoning | 2.344 | 1.061 | 0.45 |
| qwen_2_5_7b `.` math | 2.126 | 0.995 | 0.47 |
| qwen_2_5_7b `.` reasoning | 2.143 | 1.009 | 0.47 |
| phi_3_5_mini `.` math | 1.165 | 0.599 | 0.51 |
| phi_3_5_mini `.` reasoning | 1.192 | 0.610 | 0.51 |
| hermes3_8b `.` math | 2.299 | 1.046 | 0.46 |
| hermes3_8b `.` reasoning | 2.357 | 1.061 | 0.45 |
| llama3_groq_tooluse_8b `.` math | 2.301 | 1.056 | 0.46 |
| llama3_groq_tooluse_8b `.` reasoning | 2.418 | 1.103 | 0.46 |

**Spark/Jetson J/token ratio: median 0.46, range 0.44-0.51** (compare the energy-per-correct ratio range 0.39-0.69, median 0.46, whose 0.69 outlier was an accuracy effect).
