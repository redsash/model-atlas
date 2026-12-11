# Google Antigravity CLI (`agy`) & Cloud Models

Reference for cloud frontier models, two-phase orchestration, and local SDK bindings available through Google Antigravity (`agy` / Antigravity App).

- **Docs:** <https://antigravity.google/docs/models>
- **CLI Reference:** <https://antigravity.google/docs/cli/reference>
- **SDK Local Models:** <https://antigravity.google/docs/sdk/local-models>

---

## Available Cloud Reasoning Models

Availability depends on your plan (Free / Google AI Plus, Google AI Pro, Google AI Ultra, or Gemini Enterprise).

| Model | Thinking Levels | Context Window | Role & Best Fit |
| :--- | :--- | :--- | :--- |
| **Gemini 4 Neon** | `low`, `medium` (default), `high`, `xhigh` (`Extra`) | Up to 512K tokens | Flagship frontier model on Pro/Ultra/Enterprise; strong standalone reasoning and default planner inside Orchestrator. |
| **Gemini 4 Carbon** | `low`, `medium`, `high` | — | Deep reasoning model included on paid Pro, Ultra, and Enterprise; serves as the Gemini Enterprise Orchestrator planner. |
| **Gemini 4 Hydrogen** | `low`, `medium`, `high`, `xhigh` (`Extra`) | — | Fast, capable everyday model available across all plans (including Free); default Orchestrator executor for edits, builds, and tests. |
| **Claude Opus 5.5** *(thinking)* | `low`, `medium`, `high` | — | Partner frontier planner/reasoner (paid non-trial Pro, Ultra, Enterprise); selectable standalone or as Orchestrator planner. |
| **Claude Sonnet 5.5** *(thinking)* | `low`, `medium`, `high` | — | Partner coding/execution model (paid non-trial Pro, Ultra, Enterprise); selectable standalone or as Orchestrator executor. |
| **Enterprise / Legacy Models** | Varies | — | Gemini Enterprise also lists Gemini 4 Argon, Gemini 3.8/3.7/3.6 Flash, and Gemini 3.1 Pro. |

**Additional stack model:**
- **Nano Banana 2** — Used automatically by the generative image tool for UI mockups, architecture diagrams, and visual web assets.

---

## Orchestrator (Two-Phase Planner + Executor)

Selecting **Orchestrator** pairs a high-reasoning **planner** with a fast **executor** inside a single conversation:

1. **Plan phase (read-only):** The planner explores the codebase, resolves design ambiguities, and produces a concrete plan with verification rules and re-plan triggers.
2. **Execution phase:** The executor searches, edits files, runs builds/tests, and verifies results in order.
3. **Automatic hand-back:** If verification fails twice, assumptions break, or an unaddressed design choice arises, the executor returns control to the planner.

Supported pairings on Google AI Pro / Ultra (`Orchestrator (Neon)`, `Orchestrator (Carbon)`, or custom `/model` selection):
- **Planners:** Gemini 4 Neon (default), Gemini 4 Carbon, Claude Opus 5.5
- **Executors:** Gemini 4 Hydrogen (default), Gemini 4 Neon, Claude Sonnet 5.5
- **Gemini Enterprise:** Runs `gemini-pro-orchestrator` (Gemini 4 Carbon High + Gemini 4 Hydrogen High); `Orchestrator (Argon)` is also exposed in enterprise-capable configurations.

---

## Antigravity CLI (`agy`) Quick Reference

```bash
# List all model identifiers available to your account
agy models

# Launch CLI with a specific Orchestrator or standalone model
agy --model "Orchestrator (Neon)"
agy --model gemini-4-neon-xhigh

# Run headless prompt against a model
agy -p "Add input validation and run the unit tests." --model "Orchestrator (Carbon)"
```

Inside an interactive `agy` session:
- `/model` — Switch models (and press Tab on the Orchestrator row in `v1.5.14+` to customize Planner, Executor, and effort levels).
- `/effort` — Adjust thinking budget (`low`, `medium`, `high`, `xhigh`) on standalone adjustable models (Orchestrator effort is configured inside `/model`).

---

## Antigravity SDK Local-Model Options

The Python SDK (`google-antigravity`) can also drive local hardware without cloud API usage:

- **`LocalOpenAIAgentConfig`** — Connects Antigravity agents to any local OpenAI-compatible inference server (`oMLX`, `Ollama`, `LM Studio`, `vLLM`).
- **`LiteRTAgentConfig`** — Runs `.litertlm` checkpoints (such as **Gemma 4 26B A4B**, ~16.8 GB download, recommended 24 GB+ unified memory/VRAM) directly in-process via `litert-lm >= 0.19.1` with Metal (`LiteRTBackend.GPU`), NPU, or CPU acceleration.

---

## Cloud (`agy`) vs. Local (`oMLX`) Decision Guide

| Workload | Recommended Choice | Why |
| :--- | :--- | :--- |
| Multi-repo architecture, complex debugging, unfamiliar codebases | **Cloud (`agy` `Orchestrator (Neon)` / `Carbon` / `Opus 5.5`)** | Maximum frontier reasoning, multi-agent/orchestrator planning, and low-friction tool ecosystems. |
| Sensitive PII, private tax/financial modeling, internal configs | **Local (`oMLX` `Qwen3.8-27B-oQ8e-mtp`)** | Zero external data egress; 8-bit precision avoids low-bit arithmetic or prose degradation. |
| Security research, exploit reproduction, defensive/offensive audits | **Local (`oMLX` `Qwen4-35B-A3B-Cyber`)** | Intentionally reduced false refusals on authorized security prompts while keeping coding/tool accuracy intact. |
| High-volume boilerplate, offline travel coding, rapid local agent loops | **Local (`oMLX` `Qwen3.8-27B-oQ4e-mtp` / `Flash-Next`)** | Zero API token cost, persistent KV caching, and fast Apple Silicon decode. |
| Real-time live audio accompaniment | **Local (`Magenta RealTime 3`)** | Cloud round-trips cannot meet 40 ms frame streaming latency. |
