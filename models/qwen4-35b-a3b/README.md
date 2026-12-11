# Qwen4-35B-A3B

Alibaba’s flagship open-weight Qwen4 sparse Mixture-of-Experts Vision-Language Model (`qwen4_moe`) combining `~3B` active decode speed, a `20B` N-gram/PLE embedding table, an updated `2B` MTP speculative decoding head, and a native **1M-token** context window for long-horizon agentic coding and multimodal work.

*(For the surgically modified cybersecurity / reduced-refusal variant, see [Qwen4-35B-A3B-Cyber](../qwen4-35b-a3b-cyber/README.md).)*

---

## Overview & Links

- **Upstream Model Card:** <https://huggingface.co/Qwen/Qwen4-35B-A3B>
- **Mixed-Precision oMLX / MLX Builds:**
  - <https://huggingface.co/mlx-community/Qwen4-35B-A3B-oQ4e-mtp>
  - <https://huggingface.co/mlx-community/Qwen4-35B-A3B-oQ5e-mtp>
  - <https://huggingface.co/mlx-community/Qwen4-35B-A3B-oQ6e-mtp>
  - <https://huggingface.co/mlx-community/Qwen4-35B-A3B-oQ8e-mtp>
  - <https://huggingface.co/mlx-community/Qwen4-35B-A3B-oQ3e-mtp>
- **Splash DFlash2 Draft:** <https://huggingface.co/incoai/Qwen4-35B-A3B-DFlash2>
- **GGUF Builds:** <https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF>
- **License:** Apache-2.0
- **Modality / Pipeline:** `image-text-to-text` (text, images, video)

---

## Architecture & Specs

- **Parameters:** `35B` backbone (`3B` activated per token) + `20B` N-gram / Per-Layer Embedding (PLE) table (`10,000,000` bigrams/trigrams injected at layer 2) + `2B` 1-layer Multi-Token Prediction (MTP) head + Vision Encoder (`~57B` total stored parameters).
- **Layer Layout (`40` layers):** `10 × (3 × (Gated DeltaNet → MoE) → 1 × (Qwen Sparse Attention → MoE))`
  - **Gated DeltaNet:** `32` V linear-attention heads, `16` QK heads, head dim `128`
  - **Qwen Sparse Attention (QSA):** `16` Q heads, `2` KV heads, head dim `256`, RoPE dim `64`, MQA indexer (`4` query heads, `1` shared key head, budget `512` blocks / `2048` tokens)
- **Mixture of Experts & Residual:** `256` routed experts (`8` routed + `1` shared activated, expert intermediate dim `512`), hidden dim `2048`, `4`-branch Gated Residual / Hyper-Connections (bottleneck rank `256`).
- **Context Window:** `1,048,576` tokens (**1M** native context).
- **Release Highlights:** Designed for long-horizon agentic workflows, creative/frontend/3D/game coding deliverables, and tighter token efficiency with more concise thinking across effort levels. (The `2026-12-07` MTP refresh updated the MTP weights for faster speculative decoding without changing main model outputs.)

---

## Formats & Hardware Footprint

For `oMLX`, the `mlx-community/Qwen4-35B-A3B-oQ*-mtp` checkpoints pair importance-matrix mixed-precision (`oQe`) with both the vision encoder and the updated MTP module:

| Checkpoint (`mlx-community/...`) | Full Weights in Memory | With SSD N-gram Offload (`qwen4_ple_ssd_offload: true`) | N-gram Table on SSD | Fit on 64 GB Apple Silicon |
| :--- | ---: | ---: | ---: | :--- |
| `Qwen4-35B-A3B-oQ3e-mtp` | `28.7 GiB` (`30.9 GB`) | **`16.8 GiB`** (`18.1 GB`) | `12.8 GB` | Ultra-compact; unnecessary compression on 64 GB unless multi-loading |
| `Qwen4-35B-A3B-oQ4e-mtp` *(4.797 bpw backbone / 4.958 bpw total)* | `32.8 GiB` (`35.2 GB`) | **`20.9 GiB`** (`22.4 GB`) | `12.8 GB` | **Lightweight daily driver** — runs comfortably with or without SSD offload |
| `Qwen4-35B-A3B-oQ5e-mtp` | `39.0 GiB` (`41.9 GB`) | **`24.7 GiB`** (`26.5 GB`) | `15.4 GB` | **Balanced mid-precision** — easy fit with SSD offload on |
| `Qwen4-35B-A3B-oQ6e-mtp` *(6.665 bpw backbone / 6.859 bpw total)* | `45.4 GiB` (`48.7 GB`) | **`28.7 GiB`** (`30.8 GB`) | `17.9 GB` | **64 GB multitasking sweet spot** — near-lossless 6-bit with ~30+ GB headroom |
| `Qwen4-35B-A3B-oQ8e-mtp` *(8.495 bpw backbone / 8.736 bpw total)* | `57.8 GiB` (`62.1 GB`) *(too tight)* | **`36.3 GiB`** (`39.0 GB`) | `23.0 GB` | **Max-precision 8-bit** — **SSD offload required** on 64 GB; leaves ~25 GB for macOS + KV cache |

*(KV cache and runtime buffers come on top of the weight footprints above.)*

---

## Benchmarks & Strengths

Compared against dense `Qwen3.8-27B` and `Qwen3.8-Flash-Next`:
- **Agentic Coding & Terminal Speed:** Outperforms dense `Qwen3.8-27B` on multi-step agentic/coding benchmarks (e.g., `~61.8` vs. `42.2` on DeepSWE v1.1; `21.2` vs. `5.6` on Terminal Bench 4.1) while activating only `~3B` parameters per token—decoding substantially faster than 27B dense.
- **High-Precision vs. `Flash-Next`:** `Qwen3.8-Flash-Next` (`125B / 6B`) retains a higher ceiling on frontier science/coding (e.g., `91.7` vs. `86.9` GPQA; `27.1` vs. `16.1` FrontierCode-AA 2.0), but on a 64 GB Mac `Flash-Next` requires aggressive ~2.7-bit backbone quantization (`~50 GiB` RAM), whereas `Qwen4-35B-A3B` runs cleanly at **6-bit (`28.7 GiB`) or 8-bit (`36.3 GiB`)** with a **4× larger 1M context window**.

---

## Apple Silicon / Runtime Setup

### `oMLX` Configuration (`qwen4_moe`)
Two per-model settings matter for `mlx-community/Qwen4-35B-A3B-oQ*-mtp` in `oMLX`:

1. **`qwen4_ple_ssd_offload: true` (Per-model setting — not global):**
   - **Required** on 64 GB Macs for `oQ8e-mtp` (`57.8 GiB` → `36.3 GiB`).
   - Strongly recommended for `oQ6e-mtp` and `oQ5e-mtp`; optional for `oQ4e-mtp` (saves `12.8 GB`).
2. **`trust_remote_code: true` (Required for stock `oQ*-mtp`):**
   - Upstream `Qwen/Qwen4-35B-A3B` and `mlx-community/Qwen4-35B-A3B-oQ*-mtp` ship custom Python tokenizer/chat-template code (`tiktoken`) that distinguishes control tokens from regular tokens. Turn on **`trust_remote_code`** for the model before loading it in `oMLX`. *(By contrast, `Qwen4-35B-A3B-Cyber-MLX-*` uses the compatibility Jinja template and does not need `trust_remote_code`.)*

### Recommended Sampling Parameters (Official Model Card)
- **Thinking Mode (default):** `temperature = 1.0`, `top_p = 0.95`, `top_k = 20`, `min_p = 0.0`, `presence_penalty = 0.0`, `repetition_penalty = 1.0`
- **Non-thinking Mode:** `temperature = 0.7`, `top_p = 0.80`, `top_k = 20`, `min_p = 0.0`, `presence_penalty = 1.5`, `repetition_penalty = 1.0`

### Alternative Runtimes
- **`Splash >= 1.7.6`:** Supports `Qwen4-35B-A3B` MLX and GGUF checkpoints paired with `incoai/Qwen4-35B-A3B-DFlash2` speculative decoding and PLE SSD streaming.
- **Cross-Platform / Edge:** Supported by `llama.cpp`, `ollama`, `unsloth`, and Google AI Edge `LiteRT-LM`.

---

## Use Cases & Trade-offs

- **Best Fit:**
  - High-precision (`oQ6e`/`oQ8e`) 1M-context coding, frontend/visual/3D deliverables, and multi-document analysis on 64 GB Apple Silicon.
  - Everyday low-latency agentic tool calling and reasoning where dense 27B feels slow or `Flash-Next` (`oQ2.7e`) crowds memory.
  - Nuanced writing and instruction adherence at 8-bit without the roughness of 2–3 bit MoE quantization.
- **Limitations / Trade-offs:**
  - **Standard safety alignment:** Stock weights refuse ~98% of offensive/red-team security prompts (use [Qwen4-35B-A3B-Cyber](../qwen4-35b-a3b-cyber/README.md) for authorized security research).
  - **Custom tokenizer dependency:** Requires `trust_remote_code: true` for the reference `tiktoken` tokenizer/chat renderer.
  - **SSD dependency under offload:** Enabling `qwen4_ple_ssd_offload` streams layer-2 N-gram lookups from NVMe; keep checkpoints on fast internal/Thunderbolt NVMe storage.

---

## Ongoing Evaluation Log

| Date | Environment / Quant | Task / Prompt | Outcome & Notes |
| :--- | :--- | :--- | :--- |
| `2026-12-10` | `oMLX v0.8.6rc1` (`mlx-community/Qwen4-35B-A3B-oQ*-mtp`) | 64 GB Apple Silicon sizing & runtime requirements audit | Verified all `oQ3e`–`oQ8e` footprints; confirmed `qwen4_ple_ssd_offload: true` + `trust_remote_code: true` allow `oQ8e-mtp` (`36.3 GiB` resident) to run on 64 GB unified memory. |
