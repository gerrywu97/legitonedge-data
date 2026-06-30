# Determinism (k=5 repeated trials) — 5-model, both tiers

_D = mean over instances of (fraction of the k=5 runs equal to the modal output);
score-flip rate = fraction of instances whose 0/1 score is not constant across the 5 runs.
Pooled from the 4 mega-quick k=5 dirs: the 3 historical models in the 2026-05-31 reshoot
dirs, the 2 agentic-tuned models in the 2026-06-06/07 v3 dirs. Generated with
`scripts/analysis/determinism.py` run per dir (it takes one run_dir) and merged here._

## Spark

| cell | k | n | D (modal-match) | score-flip rate |
|---|--:|--:|--:|--:|
| llama_3_1_8b__spark__math | 5 | 17 | 1.000 | 0.000 |
| llama_3_1_8b__spark__reasoning | 5 | 17 | 0.988 | 0.000 |
| llama_3_1_8b__spark__tooluse | 5 | 16 | 0.988 | 0.000 |
| phi_3_5_mini__spark__math | 5 | 17 | 0.988 | 0.000 |
| phi_3_5_mini__spark__reasoning | 5 | 17 | 1.000 | 0.000 |
| phi_3_5_mini__spark__tooluse | 5 | 16 | 1.000 | 0.000 |
| qwen_2_5_7b__spark__math | 5 | 17 | 0.988 | 0.000 |
| qwen_2_5_7b__spark__reasoning | 5 | 17 | 0.988 | 0.000 |
| qwen_2_5_7b__spark__tooluse | 5 | 16 | 0.975 | 0.000 |
| hermes3_8b__spark__math | 5 | 17 | 1.000 | 0.000 |
| hermes3_8b__spark__reasoning | 5 | 17 | 0.988 | 0.000 |
| hermes3_8b__spark__tooluse | 5 | 16 | 1.000 | 0.000 |
| llama3_groq_tooluse_8b__spark__math | 5 | 17 | 1.000 | 0.000 |
| llama3_groq_tooluse_8b__spark__reasoning | 5 | 17 | 1.000 | 0.000 |
| llama3_groq_tooluse_8b__spark__tooluse | 5 | 16 | 1.000 | 0.000 |

## Jetson

| cell | k | n | D (modal-match) | score-flip rate |
|---|--:|--:|--:|--:|
| llama_3_1_8b__jetson__math | 5 | 17 | 1.000 | 0.000 |
| llama_3_1_8b__jetson__reasoning | 5 | 17 | 1.000 | 0.000 |
| llama_3_1_8b__jetson__tooluse | 5 | 16 | 1.000 | 0.000 |
| phi_3_5_mini__jetson__math | 5 | 17 | 1.000 | 0.000 |
| phi_3_5_mini__jetson__reasoning | 5 | 17 | 1.000 | 0.000 |
| phi_3_5_mini__jetson__tooluse | 5 | 16 | 1.000 | 0.000 |
| qwen_2_5_7b__jetson__math | 5 | 17 | 1.000 | 0.000 |
| qwen_2_5_7b__jetson__reasoning | 5 | 17 | 1.000 | 0.000 |
| qwen_2_5_7b__jetson__tooluse | 5 | 16 | 1.000 | 0.000 |
| hermes3_8b__jetson__math | 5 | 17 | 1.000 | 0.000 |
| hermes3_8b__jetson__reasoning | 5 | 17 | 1.000 | 0.000 |
| hermes3_8b__jetson__tooluse | 5 | 16 | 1.000 | 0.000 |
| llama3_groq_tooluse_8b__jetson__math | 5 | 17 | 1.000 | 0.000 |
| llama3_groq_tooluse_8b__jetson__reasoning | 5 | 17 | 1.000 | 0.000 |
| llama3_groq_tooluse_8b__jetson__tooluse | 5 | 16 | 1.000 | 0.000 |

## Summary

- **Jetson: fully deterministic** — D = 1.000 and score-flip rate = 0.000 on every cell (all 5 models, all 3 workloads).
- **Spark: near-deterministic** — D in [0.975, 1.000]; lowest is `qwen_2_5_7b__spark__tooluse` (D = 0.975). **No score ever flips** (score-flip rate = 0.000 on every cell), so the rare output-token differences are semantically inert.
- The 2 agentic-tuned models (hermes3_8b, llama3_groq_tooluse_8b) are at least as deterministic as the 3 historical models — perfectly deterministic on Jetson, D >= 0.988 on Spark.
