# ECE bootstrap CIs + binning sensitivity (reshoot calibration)

_Post-hoc over committed mega-quick reshoot traces; confidence-stripped re-score; (confidence, true-correct) pairs resampled, B=10,000, seed 42. Tool-use cells excluded (degenerate). ECE bin-count sweep {5,10,15,20}._

| cell | n | mean_conf | corr_acc | ECE (10-bin) | 95% CI | ECE@5 | ECE@10 | ECE@15 | ECE@20 |
|---|--:|--:|--:|--:|:--:|--:|--:|--:|--:|
| llama_3_1_8b__spark__math | 55 | 0.999 | 0.182 | 0.817 | [0.708, 0.908] | 0.817 | 0.817 | 0.817 | 0.817 |
| llama_3_1_8b__spark__reasoning | 55 | 0.982 | 0.545 | 0.436 | [0.305, 0.567] | 0.436 | 0.436 | 0.436 | 0.436 |
| phi_3_5_mini__spark__math | 76 | 0.852 | 0.263 | 0.589 | [0.482, 0.694] | 0.589 | 0.589 | 0.589 | 0.589 |
| phi_3_5_mini__spark__reasoning | 80 | 0.983 | 0.438 | 0.546 | [0.435, 0.655] | 0.546 | 0.546 | 0.546 | 0.546 |
| qwen_2_5_7b__spark__math | 85 | 0.908 | 0.294 | 0.614 | [0.508, 0.716] | 0.614 | 0.614 | 0.614 | 0.614 |
| qwen_2_5_7b__spark__reasoning | 50 | 0.935 | 0.600 | 0.335 | [0.207, 0.476] | 0.335 | 0.335 | 0.335 | 0.335 |
| hermes3_8b__spark__math | 75 | 0.920 | 0.267 | 0.787 | [0.692, 0.870] | 0.787 | 0.787 | 0.787 | 0.787 |
| hermes3_8b__spark__reasoning | 85 | 0.982 | 0.294 | 0.688 | [0.591, 0.783] | 0.688 | 0.688 | 0.700 | 0.688 |
| llama3_groq_tooluse_8b__spark__math | 15 | 1.000 | 0.000 | 1.000 | [1.000, 1.000] | 1.000 | 1.000 | 1.000 | 1.000 |
| llama3_groq_tooluse_8b__spark__reasoning | 30 | 0.925 | 0.000 | 0.925 | [0.917, 0.933] | 0.925 | 0.925 | 0.925 | 0.925 |
| llama_3_1_8b__jetson__math | 55 | 0.991 | 0.273 | 0.718 | [0.596, 0.829] | 0.718 | 0.718 | 0.718 | 0.718 |
| llama_3_1_8b__jetson__reasoning | 70 | 0.964 | 0.500 | 0.464 | [0.341, 0.587] | 0.464 | 0.464 | 0.464 | 0.464 |
| phi_3_5_mini__jetson__math | 60 | 0.992 | 0.000 | 0.992 | [0.987, 0.996] | 0.992 | 0.992 | 0.992 | 0.992 |
| phi_3_5_mini__jetson__reasoning | 70 | 0.989 | 0.429 | 0.561 | [0.444, 0.677] | 0.561 | 0.561 | 0.561 | 0.561 |
| qwen_2_5_7b__jetson__math | 85 | 0.950 | 0.294 | 0.656 | [0.554, 0.753] | 0.656 | 0.656 | 0.656 | 0.656 |
| qwen_2_5_7b__jetson__reasoning | 60 | 0.963 | 0.833 | 0.179 | [0.093, 0.274] | 0.129 | 0.179 | 0.179 | 0.179 |
| hermes3_8b__jetson__math | 80 | 0.922 | 0.312 | 0.734 | [0.633, 0.824] | 0.734 | 0.734 | 0.734 | 0.734 |
| hermes3_8b__jetson__reasoning | 85 | 0.982 | 0.294 | 0.688 | [0.591, 0.783] | 0.688 | 0.688 | 0.700 | 0.688 |
| llama3_groq_tooluse_8b__jetson__math | 20 | 1.000 | 0.000 | 1.000 | [1.000, 1.000] | 1.000 | 1.000 | 1.000 | 1.000 |
| llama3_groq_tooluse_8b__jetson__reasoning | 30 | 0.933 | 0.167 | 0.767 | [0.625, 0.902] | 0.767 | 0.767 | 0.767 | 0.767 |

**20 cells.** ECE (10-bin) range **0.179–1.000**; median 95% CI width **0.199**; max deviation across the {5,10,15,20}-bin sweep **0.050** (the overconfidence ordering is invariant to bin count).
