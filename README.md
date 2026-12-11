# Model Atlas

A living research catalog, hardware-fit reference, and evaluation index for local (Apple Silicon / MLX / GGUF) and cloud AI models.

Each model lives in its own directory under `models/<slug>/` with shareable technical notes (`README.md`) and an optional gitignored local companion doc (`LOCAL.md`) for machine-specific paths, configs, and private project mappings.

---

## Local Model Index

| Model | Type / Modality | Params (Total / Active) | Context | Runtime / Format | Summary & Best Uses |
| :--- | :--- | :--- | :--- | :--- | :--- |
| [Qwen3.8-27B](models/qwen3.8-27b/README.md) | Dense VLM (`image-text-to-text`) | `27B / 27B` | `256K` | `oMLX (oQ4e-mtp, oQ8e-mtp)` / `Splash` | Balanced everyday coding and vision workhorse at 4-bit; sharp prose, numerical accuracy, and visual critique specialist at 8-bit. |
| [Qwen3.8-Flash-Next](models/qwen3.8-flash-next/README.md) | Sparse MoE VLM + N-gram PLE | `125B / 6B` (`+51.2B` PLE) | `256K` | `oMLX (oQ2.7e-mtp + SSD PLE offload)` | Heavy multi-step agentic coding, MCP tool orchestration, and deep repository refactors; viable on 64 GB unified memory with NVMe PLE offload. |
| [Qwen4-35B-A3B](models/qwen4-35b-a3b/README.md) | Sparse MoE VLM + N-gram PLE | `35B / 3B` (`+20B` PLE + `2B` MTP) | `1M` | `oMLX (oQ4e–oQ8e-mtp + SSD PLE offload)` / `Splash` | Fast, token-efficient 1M-context workhorse for long-horizon agentic coding, visual/frontend/3D deliverables, and high-precision 6–8 bit local reasoning on 64 GB Apple Silicon. |
| [Qwen4-35B-A3B-Cyber](models/qwen4-35b-a3b-cyber/README.md) | Sparse MoE VLM + N-gram PLE (surgical cyber variant) | `35B / ~3B` (`+20.5B` PLE) | `1M` | `oMLX (MLX 4/6/8-bit)` / `Splash` or `llama.cpp` (GGUF) | Authorized cybersecurity research, vulnerability/code auditing, CVE→CWE triage, and detection engineering with intact coding and 98.9% tool-calling accuracy. |
| [Magenta RealTime 3 (MRT3)](models/magenta-realtime-3/README.md) | Full-duplex real-time audio-to-audio music model | `2.3B` (`+SpectroStream & MusicCoCa`) | `40 s` in / `20 s` out | Apple Silicon `MLX` / `C++` (`magentart::core`) | Live synchronized 48 kHz stereo musical accompaniment steered by live instrument/vocal audio, text/audio style prompts, and target instrument roles (`bass`, `drums`, `other`). |

---

## Cloud & CLI Reference

- [Google Antigravity CLI Models](cloud/antigravity.md) — Reference for frontier Gemini 4 (`Neon`, `Carbon`, `Hydrogen`), two-phase `Orchestrator` workflows, and partner Claude 5.5 models available through the `agy` CLI, plus local SDK integration options.

---

## Conventions & Privacy Boundary

To keep this repository safe to open source while maintaining personal notes, project mappings, and machine-local configs alongside each model:

- **Tracked (Public):**
  - `README.md` — Top-level model catalog and cloud reference links.
  - `cloud/antigravity.md` — Public capabilities and CLI model reference.
  - `models/<slug>/README.md` — Model card summary, architecture, quantization footprints, benchmarks, runtime setup, and ongoing evaluation logs (see [`templates/model-README.md`](templates/model-README.md)).
- **Gitignored (Private / Local Only):**
  - `LOCAL.md` — Top-level machine snapshot, installed model inventory, and personal project cross-reference.
  - `cloud/*.local.md` — Account-specific model IDs and personal routing rules.
  - `models/<slug>/LOCAL.md` — Installed checkpoints, local paths, hardware tuning overrides, and private project/idea mappings (see [`templates/LOCAL.example.md`](templates/LOCAL.example.md)).

### Pre-Push Privacy Check

Before committing or pushing to a public remote, confirm that all local companion docs are ignored and absent from the working tree status:

```bash
git status --ignored
git check-ignore -v LOCAL.md cloud/*.local.md models/*/LOCAL.md
```
