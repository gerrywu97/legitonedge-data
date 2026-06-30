# LegitOnEdge — measurement data

[![DOI](https://zenodo.org/badge/1284655282.svg)](https://zenodo.org/badge/latestdoi/1284655282)

Raw measurements and analysis outputs for **"LegitOnEdge: A Reliability Benchmark for Agentic LLMs on Edge Devices"** (submitted to IEEE Transactions on Reliability).

LegitOnEdge characterizes the on-device reliability of five instruction-tuned LLMs on two edge tiers, an NVIDIA Jetson Orin Nano and an NVIDIA DGX Spark, across mathematics, reasoning, single-call tool use, and multi-step tool use, in a five-minute mega-quick screen and a full standard run.

## Layout

Each `*-megaquick-<timestamp>/` and `*-standard-<timestamp>/` directory is one campaign. Within it, per evaluation cell (model by tier by workload):

- `MODEL__TIER__WORKLOAD.json` — per-cell summary: capability, the per-dimension reliability scores, and bootstrap 95% confidence intervals.
- `MODEL__TIER__WORKLOAD.traces.jsonl` — one JSON object per prompt, carrying the model output, the binary score, end-to-end latency, input and output token counts, per-prompt energy (`joules_interval`) and mean power, an ISO timestamp, and the on-die temperature.

The top level also holds:

- `*-state.txt` — pre-run and post-run device-state captures: thermal regime, clocks, Ollama status, and idle power baselines.
- analysis markdown — the per-figure and per-table aggregates. The `v3-*.md` files are the paper-final analyses; the earlier `v2-*`, `reshoot-*`, and `h1`/`h2`/`h3` files are kept for provenance.

## Models and hardware

Five Ollama models at 4-bit `Q4_K_M`: `llama3.1:8b-instruct`, `qwen2.5:7b-instruct`, `phi3.5:3.8b-mini-instruct`, `hermes3:8b-llama3.1`, and `llama3-groq-tool-use:8b`. Tiers: NVIDIA Jetson Orin Nano Super (JetPack 6.2, L4T R36.4.4) and NVIDIA DGX Spark (GB10, Grace-Blackwell).

## License

This dataset is released under the Creative Commons Attribution 4.0 International License (CC BY 4.0). See `LICENSE`.
