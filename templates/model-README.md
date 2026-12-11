# <Model Name>

Short one-paragraph summary of what this model is, its license, and why it is notable.

---

## Overview & Links

- **Upstream / Model Card:** `<URL>`
- **Weights / Quantizations:** `<URL>`
- **Code / Paper / Blog:** `<URL>`
- **License:** `<e.g., Apache-2.0, CC-BY-4.0>`
- **Modality / Pipeline:** `<e.g., image-text-to-text, audio-to-audio>`

---

## Architecture & Specs

- **Architecture:** `<Dense / Sparse MoE / Encoder-Decoder, attention type, etc.>`
- **Parameters:** `<Total / Active, auxiliary tables or vision/audio towers>`
- **Context Window / Receptive Field:** `<Tokens or seconds>`
- **Key Features:** `<MTP, PLE/N-gram offload, tool calling, streaming look-ahead, etc.>`

---

## Formats & Hardware Footprint

| Format / Quant | Size on Disk | Est. Memory Footprint | Precision / Notes | Target Hardware |
| :--- | ---: | ---: | :--- | :--- |
| `<quant-1>` | `<GB/GiB>` | `<GB/GiB>` | `<bpw / notes>` | `<e.g., 64 GB unified>` |

---

## Benchmarks & Strengths

Summarize published and verified benchmarks, plus where the model excels relative to sibling models.

---

## Apple Silicon / Runtime Setup

Document runtime compatibility (`oMLX`, `Splash`, `llama.cpp`, native `MLX`, `uv`, etc.), required flags, and recommended sampling or tuning settings.

---

## Use Cases & Trade-offs

- **Best Fit:**
  - `<Workflow 1>`
  - `<Workflow 2>`
- **Limitations / Trade-offs:**
  - `<Known caveats, refusal behavior, memory/speed limits>`

---

## Ongoing Evaluation Log

| Date | Environment / Quant | Task / Prompt | Outcome & Notes |
| :--- | :--- | :--- | :--- |
| `YYYY-MM-DD` | `<runtime + quant>` | `<test summary>` | `<findings>` |
