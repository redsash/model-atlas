# Qwen3.8-Flash-Next

Large-scale Qwen4-preview sparse Mixture-of-Experts VLM (`qwen4_exp`) combining fast 6B-active token decode with 125B total capacity and a 51.2B N-gram/PLE embedding table for deep agentic coding and tool orchestration.

---

## Overview & Links

- **Upstream / Quant Build:** `Jundot/Qwen3.8-Flash-Next-oQ2.7e-mtp` (Hugging Face)
- **License:** Qwen Community 1.0
- **Modality / Pipeline:** `image-text-to-text` (natively multimodal: text, images, video)

---

## Architecture & Specs

- **Architecture:** Sparse MoE VLM (`qwen4_exp`) with **Qwen Sparse Attention (QSA)** + hybrid **Gated DeltaNet**
- **Parameters:** `125B` total backbone / `6B` active per token + `51.2B` N-gram / Per-Layer Embedding (PLE) lookup table (`29.8 GiB` at 4-bit) + `2.6B` MTP head
- **Context Window:** `262,144` tokens (256K native context)
- **Speculative Decoding:** Embedded 2.6B Multi-Token Prediction (MTP) draft head

---

## Formats & Hardware Footprint

| Format / Checkpoint | Size on Disk | Est. RAM Footprint | Precision Breakdown | Role on 64 GB Apple Silicon |
| :--- | ---: | ---: | :--- | :--- |
| `Jundot/Qwen3.8-Flash-Next-oQ2.7e-mtp` | `79.8 GiB` (`47.7 GiB` backbone + `29.8 GiB` PLE + vision/MTP) | **~50 GiB** *(with SSD PLE offload enabled)* | `3.807 bpw` overall / `3.260 bpw` backbone | **Heavy agentic & tool-calling engine** — multi-file coding loops, MCP tool orchestration, complex repository migrations |

> [!WARNING]
> Without SSD PLE offload enabled, loading the full 79.8 GiB checkpoint into 64 GB unified memory will trip memory guards or thrash swap.

---

## Benchmarks & Strengths

Reported benchmark comparison vs. dense `Qwen3.8-27B`:
- **SWE-bench Pro:** `62.5` (vs. `61.7` on 27B)
- **SWE-bench Multilingual:** `81.0`
- **DeepSWE 1.1:** `58.7` (vs. `42.2` on 27B)
- **CoWorkBench:** `73.9`
- **Toolathlon Verified:** `73.5`
- **JobBench:** `55.7`
- **GPQA:** ~`91.7`

Where it wins:
- **Multi-step agentic & tool-use depth:** Large DeepSWE and Toolathlon edge over smaller dense models while decoding rapidly due to ~6B active parameters per token.

---

## Apple Silicon / Runtime Setup

### Critical 64 GB Memory Configuration in `oMLX`
When running `Qwen3.8-Flash-Next-oQ2.7e-mtp` on a 64 GB Mac:

1. Enable **`"qwen4_ple_ssd_offload": true`** in per-model settings so `oMLX` keeps the `29.8 GiB` N-gram/PLE table memory-mapped on NVMe SSD and pages sparse rows on demand (bringing unified RAM footprint down to ~50 GiB).
2. Enable **`"turboquant_kv_enabled": true`** (`4.0`-bit KV cache) if pushing deep multi-turn contexts.
3. Unload other models and pause heavy containers before loading Flash-Next so it retains safe memory headroom under 64 GB.

### Alternative Runtime (`Splash`)
- `Splash >= 1.4.0` supports `Qwen3.8-Flash-Next` via GGUF + PLE streaming (`_GGUF_ONLY_FAMILIES` in oMLX's Splash integration).

---

## Use Cases & Trade-offs

- **Best Fit:**
  - Deep, multi-file autonomous coding loops and cross-repo migrations.
  - Complex multi-tool MCP orchestration and science/reasoning tasks benefitting from 125B capacity.
- **Limitations / Trade-offs:**
  - **Aggressive 2–3 bit backbone quantization (`3.260 bpw`):** Creative, nuanced, or restrained prose can feel rougher than `Qwen3.8-27B-oQ8e-mtp`.
  - **Memory-heavy on 64 GB Macs:** Requires dedicated RAM budget (~50 GiB even with SSD PLE offload), leaving less room for concurrent Docker/container stacks or multi-model serving.
  - **License:** Qwen Community 1.0 (not Apache-2.0).

---

## Ongoing Evaluation Log

| Date | Environment / Quant | Task / Prompt | Outcome & Notes |
| :--- | :--- | :--- | :--- |
| `2026-12-07` | `oMLX v0.8.6rc1` (`oQ2.7e-mtp`) | Baseline download & 64 GB residency analysis | Identified `qwen4_ple_ssd_offload: true` requirement to reduce ~80 GiB disk checkpoint to ~50 GiB active RAM. |
