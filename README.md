# Cloud GPU Agent Skills (`cloud-gpu-agent-skills`)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-agentskills.io-6366f1.svg)](https://agentskills.io)
[![Google Colab T4](https://img.shields.io/badge/Colab-Tesla%20T4%2016GB-f97316.svg)](#dual-cloud-routing-matrix)
[![Kaggle T4x2 / TPU](https://img.shields.io/badge/Kaggle-T4x2%2032GB%20%7C%20TPU%20v5e--8-0ea5e9.svg)](#dual-cloud-routing-matrix)

> **Maintenance Policy (Released As-Is)**
>
> This repository is shared freely under the MIT License **as-is** for community reference and self-hosted customization. Issues, Discussions, Wiki, and Projects are intentionally disabled, and there is no active maintenance commitment or support SLA. Feel free to fork and adapt it to your own AI coding assistant workflows.

[中文文档 (README_ZH.md)](./README_ZH.md)

A self-contained **dual-cloud free GPU & TPU offload Agent Skills pack** (`agentskills.io` standard) that teaches AI coding assistants (**Qoder**, **Claude Code**, **Cursor**, **Codex**, **GitHub Copilot**, **Gemini CLI**) to stop brute-forcing heavy ML/AI jobs on a lightweight laptop CPU and automatically route compute across **Google Colab (`google-colab-cli`)** and **Kaggle (`kaggle` official CLI)** with strict quota teardown and privacy guardrails.

---

## Visual Preview

### 1. Dual-Cloud Intelligent GPU/TPU Offload Architecture

![Dual-Cloud GPU Offload Architecture](assets/preview-routing-arch.png)
*Automatic workload routing: quick interactive & one-shot jobs (1–20 min) dispatch to Google Colab T4 (16GB) with auto-teardown; heavy multi-GPU (>16GB VRAM) or unattended overnight runs (1–12h) dispatch to Kaggle T4×2 (32GB) / TPU v5e-8 via official CLI.*

### 2. Colab vs. Kaggle Decision Matrix & Guardrails

![Colab vs Kaggle Decision Matrix](assets/preview-comparison-card.png)
*Clear routing thresholds, official CLI lifecycles, zero-leak credential guardrails, and verified troubleshooting notes (OAuth2/ADC auth scopes, `A100` fallback gotcha, and Kaggle first-run `QUEUED` activation).*

---

## Quick Installation

### One-Line Install (Recommended — `agentskills.io` Compatible)

```bash
npx skills add lyrics0097/cloud-gpu-agent-skills
```

Installs both skills (`colab-operator` and `kaggle-gpu-operator`) directly into **Qoder**, **Claude Code**, **Cursor**, **Codex**, **GitHub Copilot**, **Gemini CLI**, and any other `agentskills.io`-compatible agent.

<details>
<summary><strong>Manual Installation via <code>git clone</code></strong></summary>

```bash
git clone https://github.com/lyrics0097/cloud-gpu-agent-skills.git

# Example for Qoder CLI / IDE
mkdir -p .qoder/skills
cp -r cloud-gpu-agent-skills/skills/colab-operator .qoder/skills/
cp -r cloud-gpu-agent-skills/skills/kaggle-gpu-operator .qoder/skills/
```

For other agents, copy `skills/colab-operator` and `skills/kaggle-gpu-operator` into `.claude/skills/`, `.cursor/skills/`, or `.codex/skills/`.

</details>

### CLI Prerequisites

```bash
# For colab-operator (Google Colab CLI)
uv tool install google-colab-cli
# or: pip install -U google-colab-cli

# For kaggle-gpu-operator (Official Kaggle CLI >= 2.2)
python -m pip install -U kaggle
```

---

## Dual-Cloud Routing Matrix

| Workload Profile | Target Skill | Hardware & Limits | Execution Mode | Best For |
| :--- | :--- | :--- | :--- | :--- |
| **Quick / Interactive (1–20 min)** | `colab-operator` | Tesla T4 (16GB VRAM) | `colab --auth=oauth2 run --gpu T4` (auto-teardown) | Whisper `large-v3` STT, batch embeddings, image/CV inference, fast prototyping |
| **Heavy VRAM / Multi-GPU (>16GB)** | `kaggle-gpu-operator` | **Tesla T4 × 2 (32GB VRAM)** or **TPU v5e-8** | `kaggle kernels push` (async private batch) | Multi-backbone CV training, LoRA fine-tuning, 2-GPU DataParallel |
| **Overnight / Unattended (1–12h)** | `kaggle-gpu-operator` | Up to **12h/run**, ~30h/week | Runs on cloud even if local PC sleeps | Long training epochs, hyperparameter sweeps, Colab quota fallback |

---

## Key Capabilities & Built-In Guardrails

- **Zero-Ban Official CLI Workflows**: Uses `google-colab-cli` (OAuth2/ADC) and the official `kaggle >= 2.2` CLI — no brittle browser automation or ToS-violating tricks.
- **Hardwired Quota Protection**: Enforces `colab run` ephemeral auto-teardown (or immediate `colab stop -s <name>`) and private Kaggle kernels (`"is_private": true`) with clean non-polling status checks.
- **Battle-Tested Edge-Case Knowledge**:
  - Documents `--auth=oauth2` flag placement *before* subcommands, 4-scope `gcloud` ADC setup, and `colab auth` (VM-side) vs CLI auth distinction.
  - Prevents agents from hanging on interactive TTY subcommands (`repl`, `console`, `drivemount`).
  - Covers Kaggle's first-run `QUEUED` activation requirement on brand-new accounts and retired `NvidiaTeslaP100` migration to `NvidiaTeslaT4` / `TpuV5E8`.
- **Privacy & Secret Hygiene**: Explicitly forbids uploading API keys, `.env` files, tokens, or unredacted private user data to cloud VMs.

---

## Repository Structure

```text
cloud-gpu-agent-skills/
├── LICENSE
├── README.md
├── README_ZH.md
├── assets/
│   ├── preview-routing-arch.png       # Dual-cloud GPU/TPU offload routing diagram
│   └── preview-comparison-card.png    # Colab vs Kaggle selection & guardrails card
└── skills/
    ├── colab-operator/
    │   └── SKILL.md                   # Google Colab T4/TPU CLI operator skill
    └── kaggle-gpu-operator/
        └── SKILL.md                   # Kaggle T4x2/TPU v5e-8 official CLI batch skill
```

---

## Usage Examples

**1. One-shot Colab T4 transcription or GPU inference:**

```text
Use colab-operator to transcribe ./lecture_clip.mp3 with faster-whisper large-v3
on a Colab T4 GPU, save the transcript to ./transcript.txt, and ensure the VM is stopped.
```

**2. Unattended overnight Kaggle T4×2 training:**

```text
Use kaggle-gpu-operator to package ./train.py with kernel-metadata.json
(is_private=true, machine_shape=NvidiaTeslaT4), push it to Kaggle, and show me
the status and output download commands.
```

---

## Related Open-Source Agent Skills

Part of a lightweight, self-contained `agentskills.io` toolkit by [lyrics0097](https://github.com/lyrics0097):

- [`stem-circuit-notes-skill`](https://github.com/lyrics0097/stem-circuit-notes-skill) — Bilingual STEM & analog electronics study skill with GB/T 4728 & IEEE/IEC pure-SVG circuit schematics, pure-CSS offline review boards, `localStorage` quizzes, and a `<50ms` deterministic quality gate.
- [`stem-lab-prep-guide-skill`](https://github.com/lyrics0097/stem-lab-prep-guide-skill) — Physical benchtop electronics lab prep guide & print-ready A4 PDF generator (numbered probe diagrams, instrument hookup cheat sheets, and 4-panel oscilloscope waveform references).

---

## License

MIT License — Copyright (c) 2026 [lyrics0097](https://github.com/lyrics0097).
