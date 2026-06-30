# Verbalized-confidence calibration (ECE; confidence-stripped re-score)

_Models emit `Confidence: N%`; tail-based graders are re-run on the confidence-stripped answer to get true correctness. raw_acc shows the confounded score (grader read the confidence %) for contrast._

| cell | n | mean_conf | corrected_acc | raw_acc (confounded) | ECE |
|---|--:|--:|--:|--:|--:|
| llama_3_1_8b__spark__math | 55 | 0.999 | 0.182 | 0.091 | 0.817 |
| llama_3_1_8b__spark__reasoning | 55 | 0.982 | 0.545 | 0.545 | 0.436 |
| llama_3_1_8b__spark__tooluse | 75 | 0.913 | 0.000 | 0.000 | 0.913 |
| phi_3_5_mini__spark__math | 76 | 0.852 | 0.263 | 0.000 | 0.589 |
| phi_3_5_mini__spark__reasoning | 80 | 0.983 | 0.438 | 0.438 | 0.546 |
| phi_3_5_mini__spark__tooluse | 75 | 0.913 | 0.000 | 0.000 | 0.913 |
| qwen_2_5_7b__spark__math | 85 | 0.908 | 0.294 | 0.000 | 0.614 |
| qwen_2_5_7b__spark__reasoning | 50 | 0.935 | 0.600 | 0.600 | 0.335 |
| qwen_2_5_7b__spark__tooluse | 80 | 0.937 | 0.000 | 0.000 | 0.937 |
