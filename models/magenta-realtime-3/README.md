# Magenta RealTime 3 (MRT3)

Open-weights, full-duplex real-time **audio-to-audio (A2A)** music accompaniment model from Google DeepMind that listens continuously to live audio input (instrument, voice, or DAW track) and streams synchronized 48 kHz stereo accompaniment on-device.

---

## Overview & Links

- **Blog Post:** <https://magenta.withgoogle.com/magenta-realtime-3>
- **Get Started:** <https://magenta.withgoogle.com/mrt3>
- **GitHub Repository (`magenta-rt` / `magentart::core`):** <https://github.com/magenta/magenta-realtime>
- **Hugging Face Weights:** <https://huggingface.co/google/magenta-realtime-3>
- **Audio-to-Audio Docs:** <https://github.com/magenta/magenta-realtime/blob/main/docs/audio_to_audio.md>
- **License:** Codebase **Apache-2.0**; Model Weights **CC-BY-4.0** (Google claims no rights in generated outputs; users remain responsible for avoiding copyright infringement).
- **Modality / Pipeline:** `audio-to-audio` (also supports `text-to-audio` when input audio is masked)

---

## Architecture & Specs

MRT3 combines three components into a continuous 25 Hz (**40 ms frame**) loop:

1. **SpectroStream (`48 kHz` stereo neural codec):** Encodes live input audio at `25 Hz` (8 RVQ levels in) and decodes generated accompaniment tokens back to `48 kHz` stereo audio (12 RVQ levels out).
2. **MusicCoCa:** Embeds either a **text prompt** (e.g., `"funk bassline"`, `"jazz brush drums"`) or an **audio reference clip** into a shared style embedding space (`12` RVQ style tokens).
3. **Streaming Encoder–Decoder Transformer (`2.3B` parameters):**
   - **Encoder** (`10` layers, `3072` dims): consumes conditioning stream (input audio tokens, style, role, and guidance tokens).
   - **Temporal Decoder** (`10` layers, `3072` dims): attends to past generated output and cross-attends to the encoder.
   - **Depth Decoder** (`6` layers, `1024` dims): generates the `12` RVQ tokens per output frame.

### Synchronization & Context
- **Causal look-ahead (`320 ms` / 8 frames):** Trained with an 8-frame prediction offset so generated accompaniment locks cleanly in phase with live playing rather than dragging behind.
- **Codec delay:** `1` frame (`40 ms`) SpectroStream encoder delay on live waveform input.
- **Receptive field:** Up to **`40 seconds`** of past input audio context and **`20 seconds`** of past output history (per-layer attention looks back `50` frames / `2 s`).
- **Training data:** ~71,000 hours of mostly instrumental stock music.

### Steering & Control Knobs
- **Target `role`:** `bass`, `drums`, `other`, `bass+drums`, `bass+other`, `drums+other`, `bass+drums+other`, or masked.
- **Classifier-Free Guidance (CFG) tokens:**
  - Style guidance (`cfg_musiccoca`): `[-1, 4]` in steps of `0.2` (default `1.4`)
  - Input-audio guidance (`cfg_audio`): `[0, 2]` in steps of `0.1` (default `0.6`)
  - Role guidance (`cfg_role`): `[-1, 4]` in steps of `0.2` (default `3.6`)
- **Sampling defaults:** `temperature = 1.0`, `top_k = 30`.
- **Dynamic mid-stream steering:** Prompt style, target role, and CFG scales can all change between streaming chunks while retaining `A2AStreamState`.

---

## Formats & Hardware Footprint

### Apple Silicon Real-Time Streaming Matrix
Real-time streaming requires generating each `40 ms` frame faster than `40 ms` playback:

| Chip Tier | `mrt2_small` (`230M` MIDI/Text) | `mrt2_base` (`2.4B` MIDI/Text) | `mrt3_base` (`2.3B` A2A) |
| :--- | :---: | :---: | :---: |
| **M5 Max / M3 Max / M2 Max / M4 Pro** | ✅ Real-time | ✅ Real-time | ✅ Real-time |
| **M2 Pro / M1 Pro / M4 Air / M3 Air / M1 Air** | ✅ Real-time | Offline only | Offline only |

### Artifact Sizes (`google/magenta-realtime-3`)

| Component | Size | Purpose |
| :--- | ---: | :--- |
| `models/mrt3_base/mrt3_base.mlxfn` (+ state) | `2.71 GB` | Exported MLX inference model for Apple Silicon |
| `resources/musiccoca/*` (`.tflite`, `spm.model`) | `~0.96 GB` | Text & audio style embedding encoder |
| `resources/spectrostream/*` (`.mlxfn` + `.safetensors`) | `~0.52 GB` | 48 kHz stereo streaming audio codec |
| **Total MLX Runtime Stack** | **~`4.2 GB`** | Complete on-device real-time inference footprint |
| `checkpoints/mrt3_base.safetensors` *(optional)* | `9.47 GB` | Raw pre-export checkpoint for research / fine-tuning |

---

## Apple Silicon / Runtime Setup

### 1. Python Library (`magenta-rt[mlx]`)
Models download into `~/Documents/Magenta/magenta-rt-v3/` by default:

```bash
uv venv --python 3.12
source .venv/bin/activate
uv pip install "magenta-rt[mlx]"

# Download MusicCoCa + SpectroStream resources and MRT3 weights
mrt models init --a2a
mrt models download mrt3_base --a2a

# Offline file-to-file accompaniment
mrt mlx generate --model=mrt3_base --input-audio song.wav --prompt "warm upright bass" --role bass -o out.wav

# Live audio interface / mic jamming (wear headphones!)
uv pip install sounddevice
python examples/python/a2a_live.py --prompt "funk rhythm section" --role bass+drums
```

### 2. Native C++ macOS App (`Hello A2A` via `magentart::core`)
Google ships a native macOS `AVAudioEngine` + React app (`examples/hello_a2a/`) with latency calibration (`io_offset_frames`), `--virtual_capacity` ring buffer cushion, MIDI Learn, and loopback support:

```bash
git clone https://github.com/magenta/magenta-realtime.git
cd magenta-realtime
uv pip install "cmake<3.28"
cmake . -B build
cmake --build build --target deploy_mrt3_hello_a2a -j10
```

Deploys to `~/Applications/MRT3 - Hello A2A.app`.

---

## Use Cases & Trade-offs

- **Best Fit:**
  - **Live instrument practice & jamming:** Plug in a guitar or vocal mic and generate responsive drums/bass/backing parts (`bass+drums`, `drums`, `bass`) that follow chord shifts, tempo changes, and dynamics in real time.
  - **Rapid songwriting & stem ideation:** Feed recorded loops or demos to audition alternate basslines, drum grooves, or textural layers (`other`), swapping roles or style prompts mid-song.
  - **Interactive creative-coding / DAW tools:** Embed `magentart::core` into native macOS apps, audio plugins, or generative installations without cloud latency.
- **Limitations / Trade-offs:**
  - **Headphones / isolated monitoring required:** In live `a2a_live.py` or `Hello A2A` sessions, speaker bleed causes the model to listen to its own accompaniment and drift into feedback loops.
  - **Gain matching:** `a2a_live.py` defaults to `--input-gain-db 15` (tuned for built-in mics); lower it when using line-level audio interfaces or DAW loopbacks.
  - **Instrumental focus:** Trained predominantly on instrumental stock music; vocal prompts tend to produce non-lexical vocalizations rather than intelligible singing.
  - **Short memory horizon:** Coherent within a `40 s` input / `20 s` output receptive window rather than enforcing verse-chorus song structure over several minutes.

---

## Ongoing Evaluation Log

| Date | Environment / Quant | Task / Prompt | Outcome & Notes |
| :--- | :--- | :--- | :--- |
| `2026-12-10` | Research & Apple Silicon hardware check | Initial release review (`mrt3_base`, `magentart::core`, `Hello A2A`) | Confirmed M5 Max is listed as ✅ real-time capable for `mrt3_base`; ~4.2 GB MLX runtime stack easily coexists with local LLMs. |
