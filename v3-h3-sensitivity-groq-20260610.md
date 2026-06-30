# H3 sensitivity — influence of the degenerate groq-tool-use cells

_Pearson r between capability and the 5-dim balanced reliability composite,
recomputed from the canonical committed table (v3-h3-20260608.md); percentile
bootstrap CI95, B=10,000, seed 42, i.i.d. over cells. The three floored
cells are: groq math x2 (ECE=1.00 -> calibration=0) and groq Spark-reasoning
(throughput-slope -0.132 tok/s/min vs the 0.05 anchor -> dimension=0; the
geometric mean then collapses the composite)._

| subset | n | Pearson r | CI95 |
|---|--:|--:|:--|
| all 20 cells (fidelity check) | 20 | +0.648 | [+0.252, +0.896] |
| excl. groq-tool-use model (16 cells) | 16 | +0.483 | [-0.020, +0.852] |
| excl. floored cells rel<0.1 (17 cells) | 17 | +0.477 | [+0.003, +0.828] |

Removing the groq-tool-use model returns the point estimate to the v2-era
value (~0.5): the v3 strengthening of the full-composite correlation is
substantially anchored by one degenerate model. Interpretation belongs with
the calibration decomposition (v3-composite-sensitivity-20260608.md): the
no-calibration composite is uncorrelated with capability regardless of the
groq cells.
