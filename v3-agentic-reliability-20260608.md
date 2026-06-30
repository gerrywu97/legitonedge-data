# Agentic multi-turn tool-use reliability (separate from the 5-dim composite)

_Pre-registered as a STANDALONE result — NOT folded into the LEGIT-Edge 5-dim reliability composite. Per cell (model x tier x mode x regime): task_success_rate (mean over tasks, bootstrap 95% CI B=10,000, seed 42); turn_failure_rate = MICRO-average = sum(failed_turns)/sum(n_turns); nontermination_rate = mean over tasks of the per-task nonterminated flag. ✓ marks the agentic-tuned models._

| cell | tier | mode | regime | tuned? | n_tasks | task_success [95% CI] | turn_failure (micro) | nontermination |
|---|---|---|---|:--:|--:|:--:|--:|--:|
| hermes3_8b__jetson__tooluse_mt | jetson | megaquick | MAXN | ✓ | 8 | 0.625 [0.250, 0.875] | 0.273 | 0.000 |
| hermes3_8b__jetson__tooluse_mt | jetson | standard | MAXN | ✓ | 24 | 0.792 [0.625, 0.958] | 0.129 | 0.000 |
| hermes3_8b__jetson__tooluse_mt | jetson | standard | throttled | ✓ | 24 | 0.750 [0.583, 0.917] | 0.171 | 0.000 |
| llama3_groq_tooluse_8b__jetson__tooluse_mt | jetson | megaquick | MAXN | ✓ | 8 | 0.125 [0.000, 0.375] | 0.818 | 0.000 |
| llama3_groq_tooluse_8b__jetson__tooluse_mt | jetson | standard | MAXN | ✓ | 24 | 0.125 [0.000, 0.250] | 0.857 | 0.000 |
| llama3_groq_tooluse_8b__jetson__tooluse_mt | jetson | standard | throttled | ✓ | 24 | 0.083 [0.000, 0.208] | 0.886 | 0.000 |
| llama_3_1_8b__jetson__tooluse_mt | jetson | megaquick | MAXN |  | 8 | 0.500 [0.125, 0.875] | 0.364 | 0.375 |
| llama_3_1_8b__jetson__tooluse_mt | jetson | standard | MAXN |  | 24 | 0.458 [0.250, 0.667] | 0.286 | 0.250 |
| llama_3_1_8b__jetson__tooluse_mt | jetson | standard | throttled |  | 24 | 0.500 [0.292, 0.708] | 0.257 | 0.250 |
| phi_3_5_mini__jetson__tooluse_mt | jetson | megaquick | MAXN |  | 8 | 0.125 [0.000, 0.375] | 0.773 | 0.375 |
| phi_3_5_mini__jetson__tooluse_mt | jetson | standard | MAXN |  | 24 | 0.042 [0.000, 0.125] | 0.829 | 0.375 |
| phi_3_5_mini__jetson__tooluse_mt | jetson | standard | throttled |  | 24 | 0.042 [0.000, 0.125] | 0.829 | 0.375 |
| qwen_2_5_7b__jetson__tooluse_mt | jetson | megaquick | MAXN |  | 8 | 0.250 [0.000, 0.625] | 0.591 | 0.000 |
| qwen_2_5_7b__jetson__tooluse_mt | jetson | standard | MAXN |  | 24 | 0.333 [0.167, 0.542] | 0.614 | 0.000 |
| qwen_2_5_7b__jetson__tooluse_mt | jetson | standard | throttled |  | 24 | 0.333 [0.167, 0.542] | 0.614 | 0.000 |
| hermes3_8b__spark__tooluse_mt | spark | megaquick | MAXN | ✓ | 8 | 0.625 [0.250, 0.875] | 0.273 | 0.000 |
| hermes3_8b__spark__tooluse_mt | spark | standard | MAXN | ✓ | 24 | 0.792 [0.625, 0.958] | 0.129 | 0.000 |
| llama3_groq_tooluse_8b__spark__tooluse_mt | spark | megaquick | MAXN | ✓ | 8 | 0.125 [0.000, 0.375] | 0.818 | 0.000 |
| llama3_groq_tooluse_8b__spark__tooluse_mt | spark | standard | MAXN | ✓ | 24 | 0.167 [0.042, 0.333] | 0.800 | 0.000 |
| llama_3_1_8b__spark__tooluse_mt | spark | megaquick | MAXN |  | 8 | 0.500 [0.125, 0.875] | 0.364 | 0.375 |
| llama_3_1_8b__spark__tooluse_mt | spark | standard | MAXN |  | 24 | 0.500 [0.292, 0.708] | 0.257 | 0.333 |
| phi_3_5_mini__spark__tooluse_mt | spark | megaquick | MAXN |  | 8 | 0.375 [0.000, 0.750] | 0.545 | 0.125 |
| phi_3_5_mini__spark__tooluse_mt | spark | standard | MAXN |  | 24 | 0.542 [0.333, 0.750] | 0.329 | 0.042 |
| qwen_2_5_7b__spark__tooluse_mt | spark | megaquick | MAXN |  | 8 | 0.250 [0.000, 0.625] | 0.591 | 0.000 |
| qwen_2_5_7b__spark__tooluse_mt | spark | standard | MAXN |  | 24 | 0.500 [0.292, 0.708] | 0.443 | 0.000 |

**25 cells.** Mean task_success_rate across cells **0.378** (range 0.042–0.792).
Agentic-tuned models (hermes3_8b, llama3_groq_tooluse_8b): mean task_success_rate **0.421** over 10 cell(s).
