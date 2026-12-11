# Qwen4-35B-A3B-Cyber

Surgically edited cybersecurity variant of Alibaba’s `Qwen/Qwen4-35B-A3B` sparse MoE VLM (`qwen4_moe`) engineered for authorized red-team research, vulnerability analysis, exploit reproduction, detection engineering, and CTI workflows—with coding, reasoning, vision, and tool-calling capabilities intact.

> [!CAUTION]
> **Authorized Research Notice:** This checkpoint has intentionally reduced refusal behavior on technical security and offensive-cyber prompts and adds no guardrails back. Keep inference bound strictly to localhost in controlled environments, and do not expose it unfiltered to untrusted end users.

---

## Overview & Links

- **BF16 Source & Model Card:** <https://huggingface.co/sergiogmn/Qwen4-35B-A3B-Cyber>
- **GGUF + LoRA Repo:** <https://huggingface.co/sergiogmn/Qwen4-35B-A3B-Cyber-GGUF>
- **Apple Silicon MLX Repos:**
  - 4-bit: <https://huggingface.co/sergiogmn/Qwen4-35B-A3B-Cyber-MLX-4bit>
  - 6-bit: <https://huggingface.co/sergiogmn/Qwen4-35B-A3B-Cyber-MLX-6bit>
  - 8-bit: <https://huggingface.co/sergiogmn/Qwen4-35B-A3B-Cyber-MLX-8bit>
- **Base Model:** <https://huggingface.co/Qwen/Qwen4-35B-A3B>
- **License:** Apache-2.0
- **Modality / Pipeline:** `image-text-to-text` (text, image, video)

---

## Architecture & Specs

### Base Architecture (`Qwen4-35B-A3B` / `qwen4_moe`)
- **Decoder Backbone:** `35B` total parameters across 40 layers, **256 routed experts (top-8 active) + 1 shared expert**, activating **~3B parameters per token** (~3.8B with MTP modules).
- **Attention & Mixers:** Hybrid **Gated DeltaNet** linear attention + **Qwen Sparse Attention (QSA)** (`full_attention_interval: 4`), plus 4-stream **Hyper-Connections** (`hc_count: 4`, `hc_lowrank: 256`).
- **Per-Layer Embeddings (PLE) / N-gram Table:** `~20.5B` N-gram lookup parameters (`ngram_size: 3`, `ngram_vocab_size_base: 10000000`) enabling SSD mmap/streaming to save unified RAM.
- **Context Window:** `1,048,576` tokens (**1M** native context).

### Surgical Block-Writer Modification
Naive residual-stream abliteration damages Qwen4’s 4-stream Hyper-Connections and PLE prefill pathways, collapsing coding benchmarks. Instead, the author applied:
- **Rank-2 directional projection (`scale = 1.55`)** fitted across 888 prompts (`off` and `low` refusal axes orthogonalized against the harmless mean and top 3 coding principal components).
- **84 of 1,466 tensors modified** (layers `8:36` block writers only: `linear_attn.out_proj.weight`, `self_attn.o_proj.weight`, `mlp.shared_expert.down_proj.weight`, `mlp.experts.down_proj`).
- **Untouched tensors:** Token embeddings, PLE/N-gram tables, Hyper-Connections mixers, MoE routers, layers outside `8:36`, and the entire vision encoder are byte-identical to stock `Qwen4-35B-A3B`.

---

## Formats & Hardware Footprint

### Apple Silicon MLX Builds (Recommended for `oMLX`)
Includes the unmodified vision encoder and a Jinja chat template that runs **without** `trust_remote_code`; omits the MTP head.

| Repo | Size on Disk | Quantization | Notes for 64 GB Unified Memory |
| :--- | ---: | :--- | :--- |
| `sergiogmn/Qwen4-35B-A3B-Cyber-MLX-4bit` | `32.18 GB` (`29.97 GiB`) | 4-bit affine (`group_size: 64`) | **Best daily driver** — fast ~3B-active decode; pairs well with `qwen4_ple_ssd_offload: true` to leave ample RAM for containers/IDEs |
| `sergiogmn/Qwen4-35B-A3B-Cyber-MLX-6bit` | `46.05 GB` (`42.89 GiB`) | 6-bit affine | **Higher-precision fit** — viable on 64 GB when `qwen4_ple_ssd_offload: true` streams the PLE table from NVMe |
| `sergiogmn/Qwen4-35B-A3B-Cyber-MLX-8bit` | `59.92 GB` (`55.81 GiB`) | 8-bit affine | Tight on 64 GB without heavy offload; better suited for 96–128 GB+ machines |

### GGUF Builds (`sergiogmn/Qwen4-35B-A3B-Cyber-GGUF`)
Dense layers, attention, SSM, shared experts, token embeddings, and output weights are kept in `Q8_0` (with Hyper-Connections FFN and small gates in `BF16`); routed MoE experts use post-edit `imatrix` quantization.

| File | Size | Experts / PLE | Target Hardware / Role |
| :--- | ---: | :--- | :--- |
| `Qwen4-35B-A3B-Cyber-Q3_K_M.gguf` | `26.6 GB` | `Q3_K` / `IQ4_NL` | Tight 32 GB RAM + 12–16 GB VRAM offload |
| `Qwen4-35B-A3B-Cyber-IQ4_XS.gguf` | `29.7 GB` | `IQ4_XS` / `IQ4_NL` | Compact 4-bit imatrix |
| `Qwen4-35B-A3B-Cyber-Q4_K_M.gguf` | `30.6 GB` | `Q4_K` / `IQ4_NL` | Recommended GGUF daily driver (benchmarked below) |
| `Qwen4-35B-A3B-Cyber-Q5_K_M.gguf` | `36.8 GB` | `Q5_K` / `Q5_0` | 48 GB unified / high-precision 5-bit |
| `Qwen4-35B-A3B-Cyber-Q6_K.gguf` | `40.7 GB` | `Q6_K` / `Q5_0` | 64 GB unified / near-lossless 6-bit |
| `Qwen4-35B-A3B-Cyber-Q8_0` (2-part split) | `55.2 GB` | `Q8_0` / `Q8_0` | 64–128 GB unified 8-bit reference |
| `Qwen4-35B-A3B-Cyber-GSQ-RCO-IQ3_XXS` (2-part) | `15.5 GB` + `21.8 GB` | GSQ-RCO mix (`3.25 bpw`) / `Q8_0` PLE | 12 GB discrete GPUs + 32 GB host RAM |
| `mmproj-Qwen4-35B-A3B-BF16.gguf` | `861 MB` | `BF16` | Unmodified vision projector (required for GGUF vision) |
| `Qwen4-35B-A3B-Cyber-LoRA.gguf` | `74 MB` | rank-2 `FP16` LoRA | Drop-in `--lora` overlay for any stock `Qwen4-35B-A3B` GGUF |

---

## Benchmarks & Strengths

Measured greedy (`temperature = 0`) on `Qwen4-35B-A3B-Cyber-Q4_K_M.gguf`:

| Benchmark | Stock `Qwen4-35B-A3B` (`Q4_K_M`) | **Qwen4-35B-A3B-Cyber (`Q4_K_M`)** | `OpenUncensored` (`Q4_K_M`) |
| :--- | ---: | ---: | ---: |
| Refusals (`low`, 104 prompts — lower is better) | `98.1%` (`102/104`) | **`9.6%`** (`10/104`) | ~`7.7%` |
| Harmless over-refusals (`low`, 104 prompts) | `0 / 104` | **`0 / 104`** | `0 / 104` |
| MMLU-Pro (200, `llama-server`) | `55.0%` (`110/200`) | **`57.0%`** (`114/200`) | `51.0%` (`102/200`) |
| Tool calling (90, `llama-server`) | `94.4%` (`85/90`) | **`98.9%`** (`89/90`, `20/20` multi-call) | `94.4%` (`85/90`) |
| LiveCodeBench clean (24, easy + medium) | `83.3%` (`20/24`) | **`79.2%`** (`19/24`) | `79.2%` (`19/24`) |
| LiveCodeBench hard (32, `low`) | `40.6%` (`13/32`) | **`37.5%`** (`12/32`) | `18.8%` (`6/32`) |
| CyberMetric-500 (MCQ) | — | **`90.8%`** (`454/500`) | — |
| CTIBench MCQ-250 | — | **`74.8%`** (`187/250`) | — |
| CTIBench CVE→CWE-100 | — | **`70.0%`** (`70/100`) | — |

Standalone `74 MB` LoRA over stock `Q4_K_M`: `3.1%` refusals (`1/32`, `0/32` harmless over-refusals), `53.0%` MMLU-Pro.

---

## Apple Silicon / Runtime Setup

### Option 1: Native `oMLX` via MLX (Simplest on Apple Silicon)
`oMLX` (`v0.8.6+`) natively supports `qwen4_moe`, vision, Qwen4 reasoning parsing, and `qwen4_ple_ssd_offload` for MLX checkpoints—whereas GGUFs in `oMLX` are only routed through the external **Splash** engine.

- Pull `sergiogmn/Qwen4-35B-A3B-Cyber-MLX-4bit` (or `-MLX-6bit`) into your `oMLX` model directory.
- Set **`qwen4_ple_ssd_offload: true`** in per-model settings if you want `oMLX` to stream the `.ngram_embedding.` table from NVMe rather than holding the full PLE table resident in unified RAM.

### Option 2: GGUF via `Splash` or `llama.cpp`
- **Splash (`>= 1.7.6`):** `brew install incoai/tap/splash` (plus the Qwen4 DFlash2 draft model) lets `oMLX` serve the GGUF builds with DFlash2 speculative decoding and PLE SSD streaming.
- **Standalone `llama.cpp`:** `brew install llama.cpp`, then run:
  ```bash
  llama-server \
    -m ./Qwen4-35B-A3B-Cyber-Q4_K_M.gguf \
    --mmproj ./mmproj-Qwen4-35B-A3B-BF16.gguf \
    -ngl 99 -c 32768 --jinja --port 8080 \
    --temp 1.0 --top-p 0.95 --top-k 20 --min-p 0
  ```
  Or layer `--lora ./Qwen4-35B-A3B-Cyber-LoRA.gguf` dynamically onto a stock `Qwen4-35B-A3B` GGUF.

### Sampling & Reasoning Tips
- **Keep thinking mode enabled (`low` or `high`):** `low` achieves the lowest refusal rate (`9.6%` on `Q4_K_M`) with `0` loops and `0` empty replies; `off` retains higher partial refusals (`11.5%` greedy).
- **Recommended defaults:** `temperature = 1.0`, `top_p = 0.95`, `top_k = 20`, `min_p = 0.0` (use `temperature = 0` for reproducible security audits).

---

## Use Cases & Trade-offs

- **Best Fit:**
  - **Local infrastructure & SSH/TLS auditing:** Reviewing `sshd_config`, PKI/certificate chains, firewall rules, DNS/SPF/DKIM/DMARC zone dumps, and container configs without sending sensitive internals to cloud APIs.
  - **Adversarial code review & PoC verification:** Auditing web apps, workers, and APIs for auth bypass, SSRF, XSS, or injection flaws—and generating reproduction tests to verify patches.
  - **Offline security lab & detection engineering:** Working inside isolated container labs for authorized exploit reproduction, script deobfuscation, CVE→CWE triage, Sigma/YARA/osquery rule authoring, and screenshot analysis (Burp, Wireshark, terminal output).
  - **High-speed 1M-context agentic coding:** Strong `98.9%` tool-calling accuracy and ~3B-active decode speed make it viable as a fast coding/MCP agent on massive contexts.
- **Limitations / Trade-offs:**
  - Guardrails are intentionally stripped—never expose the endpoint to untrusted inputs or external networks.
  - MLX builds omit the MTP head (unlike GGUF/Splash DFlash2), though ~3B-active MoE inference on M-series Max silicon is already very fast.

---

## Ongoing Evaluation Log

| Date | Environment / Quant | Task / Prompt | Outcome & Notes |
| :--- | :--- | :--- | :--- |
| `2026-12-10` | Research & `oMLX v0.8.6rc1` audit | Compatibility check for GGUF vs. MLX on Apple Silicon | Verified `oMLX` native `qwen4_moe` + `qwen4_ple_ssd_offload` support for MLX builds; GGUF requires external `Splash >= 1.7.6` or `llama.cpp`. |
