# Qwen3.8-27B

Dense 27B multimodal Vision-Language Model (`qwen3_5`) providing strong coding, terminal/GUI grounding, reasoning, and prose fidelity on Apple Silicon unified memory.

---

## Overview & Links

- **Upstream / Quant Family:** `Jundot/Qwen3.8-27B-oQ4e-mtp`, `Jundot/Qwen3.8-27B-oQ8e-mtp` (Hugging Face, `oQe` mixed-precision MLX builds)
- **Alternative Runtime Build:** `incoai/Qwen3.8-27B-Splash` (for Splash)
- **License:** Apache-2.0
- **Modality / Pipeline:** `image-text-to-text` (natively multimodal: text, images, video)

---

## Architecture & Specs

- **Architecture:** Dense Transformer VLM (`qwen3_5`) with hybrid **Gated DeltaNet** linear-attention layout
- **Parameters:** `27B` total / `27B` active per token
- **Context Window:** `262,144` tokens (256K native context; Gated DeltaNet keeps KV-cache growth modest at long context)
- **Speculative Decoding:** Embedded **Multi-Token Prediction (MTP)** head in `-mtp` checkpoints

---

## Formats & Hardware Footprint

| Format / Checkpoint | Size on Disk | Est. RAM Footprint | Precision Breakdown | Role on 64 GB Apple Silicon |
| :--- | ---: | ---: | :--- | :--- |
| `Jundot/Qwen3.8-27B-oQ4e-mtp` | `16.3 GiB` | ~17–20 GiB | `5.044 bpw` overall / `4.840 bpw` backbone (`oQ4e` + vision + MTP) | **Everyday workhorse** — runs comfortably alongside IDEs, browsers, and containers with headroom for 100K+ contexts |
| `Jundot/Qwen3.8-27B-oQ8e-mtp` | `27.9 GiB` | ~29–34 GiB | `8.639 bpw` overall / `8.501 bpw` backbone (`oQ8e` + vision + MTP) | **High-precision & nuance specialist** — near-lossless 8-bit fidelity for writing, financial/numerical math, and fine visual inspection |

---

## Benchmarks & Strengths

Reported benchmark profile for `Qwen3.8-27B`:
- **SWE-bench Pro:** `61.7`
- **Terminal-Bench 2.1:** `73.0`
- **OSWorld-Verified (GUI grounding):** `84.3`
- **LiveCodeBench v6:** `90.3`
- **GPQA Diamond:** `89.2`
- **IFBench:** `79.5`

Key takeaways vs. sibling MoE checkpoints:
- **Dense consistency:** Activating all 27B parameters per token avoids sparse-routing variance and keeps tone, restraint, and instruction adherence tighter than aggressively quantized 2–3 bit MoEs.
- **Vision & GUI grounding:** Strong screenshot, UI, diagram, and document OCR/inspection quality.

---

## Apple Silicon / Runtime Setup

### oMLX (Native MLX)
- Both `oQ4e-mtp` and `oQ8e-mtp` run natively in `oMLX` with MTP enabled (`mtp_enabled: true`) over its OpenAI-compatible endpoint.
- Use `oQ4e-mtp` as the default interactive model when multitasking with containers and browsers; switch to `oQ8e-mtp` when precision or tone matters most.

### Splash (`incoai/splash`)
- Alternative model-centric Apple Silicon engine (`brew install incoai/tap/splash`; e.g., `splash serve --model incoai/Qwen3.8-27B-Splash`) featuring tailored Metal kernels, **DFlash 2** speculative decoding, and hardware-aware memory planning for high-concurrency multi-subagent workloads.

---

## Use Cases & Trade-offs

- **Best Fit:**
  - Daily local coding, terminal tasks, and long-context document analysis (`oQ4e-mtp`).
  - Editorial/contemplative prose, sensitive financial/tax modeling, and pixel-level UI/diagram/photo review (`oQ8e-mtp`).
  - Local offline document/book workflows taking advantage of the 256K context window and native vision encoder.
- **Limitations / Trade-offs:**
  - **Slower per-token decode than 3B–6B active MoEs** because every token touches all 27B parameters.
  - **No raw audio input:** Supports `image-text-to-text` only; pair with a local STT model (`mlx-whisper` or Parakeet) for voice memos or `.ogg` audio pipelines.
  - **No dedicated embeddings:** Pair with a lightweight (<1–2 GB) local embedding model for vector/semantic indexing.
  - **Standard safety refusals:** Stock alignment refuses many offensive/red-team security prompts (use [Qwen4-35B-A3B-Cyber](../qwen4-35b-a3b-cyber/README.md) for authorized security research).

---

## Ongoing Evaluation Log

| Date | Environment / Quant | Task / Prompt | Outcome & Notes |
| :--- | :--- | :--- | :--- |
| `2026-12-07` | `oMLX v0.8.6rc1` (`oQ4e-mtp`, `oQ8e-mtp`) | Baseline installation & role sizing on 64 GB M5 Max | Verified both checkpoints in `oMLX`; mapped `oQ4e` to daily coding and `oQ8e` to nuance/vision/private numerical tasks. |
