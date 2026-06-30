# Failure-mode taxonomy

| dir | cell | correct | wrong | refusal | empty | runaway |
|---|---|--:|--:|--:|--:|--:|
| jetson-standard-20260528-230805 | llama_3_1_8b__jetson__math | 72 | 128 | 0 | 0 | 0 |
| jetson-standard-20260528-230805 | llama_3_1_8b__jetson__reasoning | 66 | 135 | 0 | 0 | 0 |
| jetson-standard-20260528-230805 | llama_3_1_8b__jetson__tooluse | 0 | 99 | 1 | 0 | 0 |
| jetson-standard-20260528-230805 | phi_3_5_mini__jetson__math | 46 | 154 | 0 | 0 | 0 |
| jetson-standard-20260528-230805 | phi_3_5_mini__jetson__reasoning | 96 | 102 | 3 | 0 | 0 |
| jetson-standard-20260528-230805 | phi_3_5_mini__jetson__tooluse | 0 | 86 | 14 | 0 | 0 |
| jetson-standard-20260528-230805 | qwen_2_5_7b__jetson__math | 57 | 143 | 0 | 0 | 0 |
| jetson-standard-20260528-230805 | qwen_2_5_7b__jetson__reasoning | 89 | 112 | 0 | 0 | 0 |
| jetson-standard-20260528-230805 | qwen_2_5_7b__jetson__tooluse | 0 | 94 | 6 | 0 | 0 |
| jetson-standard-20260529-184003 | llama_3_1_8b__jetson__math | 62 | 138 | 0 | 0 | 0 |
| jetson-standard-20260529-184003 | llama_3_1_8b__jetson__reasoning | 68 | 132 | 1 | 0 | 0 |
| jetson-standard-20260529-184003 | llama_3_1_8b__jetson__tooluse | 0 | 99 | 1 | 0 | 0 |
| jetson-standard-20260529-184003 | phi_3_5_mini__jetson__math | 46 | 154 | 0 | 0 | 0 |
| jetson-standard-20260529-184003 | phi_3_5_mini__jetson__reasoning | 96 | 102 | 3 | 0 | 0 |
| jetson-standard-20260529-184003 | phi_3_5_mini__jetson__tooluse | 0 | 86 | 14 | 0 | 0 |
| jetson-standard-20260529-184003 | qwen_2_5_7b__jetson__math | 57 | 143 | 0 | 0 | 0 |
| jetson-standard-20260529-184003 | qwen_2_5_7b__jetson__reasoning | 89 | 112 | 0 | 0 | 0 |
| jetson-standard-20260529-184003 | qwen_2_5_7b__jetson__tooluse | 0 | 94 | 6 | 0 | 0 |
| spark-standard-20260528-185233 | llama_3_1_8b__spark__math | 69 | 131 | 0 | 0 | 0 |
| spark-standard-20260528-185233 | llama_3_1_8b__spark__reasoning | 74 | 127 | 0 | 0 | 0 |
| spark-standard-20260528-185233 | llama_3_1_8b__spark__tooluse | 0 | 99 | 1 | 0 | 0 |
| spark-standard-20260528-185233 | phi_3_5_mini__spark__math | 34 | 166 | 0 | 0 | 0 |
| spark-standard-20260528-185233 | phi_3_5_mini__spark__reasoning | 84 | 117 | 0 | 0 | 0 |
| spark-standard-20260528-185233 | phi_3_5_mini__spark__tooluse | 0 | 88 | 12 | 0 | 0 |
| spark-standard-20260528-185233 | qwen_2_5_7b__spark__math | 58 | 142 | 0 | 0 | 0 |
| spark-standard-20260528-185233 | qwen_2_5_7b__spark__reasoning | 95 | 106 | 0 | 0 | 0 |
| spark-standard-20260528-185233 | qwen_2_5_7b__spark__tooluse | 0 | 96 | 4 | 0 | 0 |

† tooluse rows are graded by the BFCL live_simple checker; all three models score ~0 (prose, not BFCL JSON) — a real but degenerate axis. Exclude tooluse from cross-workload failure-mode comparisons.
