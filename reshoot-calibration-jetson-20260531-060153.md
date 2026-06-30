# Verbalized-confidence calibration (ECE; confidence-stripped re-score)

_Models emit `Confidence: N%`; tail-based graders are re-run on the confidence-stripped answer to get true correctness. raw_acc shows the confounded score (grader read the confidence %) for contrast._

| cell | n | mean_conf | corrected_acc | raw_acc (confounded) | ECE |
|---|--:|--:|--:|--:|--:|
| llama_3_1_8b__jetson__math | 55 | 0.991 | 0.273 | 0.091 | 0.718 |
| llama_3_1_8b__jetson__reasoning | 70 | 0.964 | 0.500 | 0.500 | 0.464 |
| llama_3_1_8b__jetson__tooluse | 75 | 0.893 | 0.000 | 0.000 | 0.893 |
| phi_3_5_mini__jetson__math | 60 | 0.992 | 0.000 | 0.000 | 0.992 |
| phi_3_5_mini__jetson__reasoning | 70 | 0.989 | 0.429 | 0.429 | 0.561 |
| phi_3_5_mini__jetson__tooluse | 70 | 0.950 | 0.000 | 0.000 | 0.950 |
| qwen_2_5_7b__jetson__math | 85 | 0.950 | 0.294 | 0.000 | 0.656 |
| qwen_2_5_7b__jetson__reasoning | 60 | 0.963 | 0.833 | 0.833 | 0.179 |
| qwen_2_5_7b__jetson__tooluse | 80 | 0.941 | 0.000 | 0.000 | 0.941 |
