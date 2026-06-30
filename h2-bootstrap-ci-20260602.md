# H2 extrapolation error -- bootstrap 95% CIs on the median |mq-std|/std

Percentile bootstrap over cells (B=10,000, seed=42); tool-use dropped.
Pre-registered band: median |mq-std|/std <= 0.15.
Per-cell source: h2-crosstier-v2-20260530-235036.md (math+reasoning).

## cross-tier (n=12)

| dim | median | CI95 | within band? |
|---|--:|---|:--:|
| cap | 0.169 | [0.069, 0.217] | no |
| p50 | 0.055 | [0.022, 0.090] | yes |
| p99 | 0.007 | [0.004, 0.391] | yes |

worst-of-three: cap = 0.169 CI95 [0.069, 0.217] -> EXCEEDS the 0.15 band.

## jetson (n=6)

| dim | median | CI95 | within band? |
|---|--:|---|:--:|
| cap | 0.208 | [0.069, 0.235] | no |
| p50 | 0.042 | [0.004, 0.107] | yes |
| p99 | 0.247 | [0.003, 0.812] | no |

worst-of-three: p99 = 0.247 CI95 [0.003, 0.812] -> EXCEEDS the 0.15 band.

## spark (n=6)

| dim | median | CI95 | within band? |
|---|--:|---|:--:|
| cap | 0.151 | [0.021, 0.195] | no |
| p50 | 0.067 | [0.030, 0.090] | yes |
| p99 | 0.007 | [0.004, 0.278] | yes |

worst-of-three: cap = 0.151 CI95 [0.021, 0.195] -> EXCEEDS the 0.15 band.

