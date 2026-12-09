```text
ziang@ucl:~$ whoami --verbose
  name      : Ziang Shi (石子昂)
  role      : Speech Algorithm & AI Systems Engineer
  education : MSc Scientific & Data Intensive Computing @ UCL
  focus     : 专注实时语音交互链路、全双工语音 Agent、推理并发优化与可复现评测体系

ziang@ucl:~$ speech-pipeline --mode full-duplex
  [mic] ▁▂▅▇█▆▃▁ ─▶ VAD ─▶ Streaming ASR ─▶ CausalTurnGRU ─▶ Barge-in FSM ─▶ TTS ─▶ [out]
                    └─────── EOT 420ms · Barge-in P50 420ms · Decode RTF 0.46 ───────┘
```

> **Working Principles**
> - *Measure before optimizing; revert fast when quality regresses.*
> - *Every millisecond in voice interaction shows — chasing sub-500ms full-duplex turn-taking on consumer GPUs.*

### Featured Projects

| Project | Focus | Highlights |
|---|---|---|
| [**MambaVoiceLab**](https://github.com/szaaaaaa/MambaVoiceLab) | Full-Duplex Local Voice Agent & Benchmark | Streaming ASR + `CausalTurnGRU` turn-taking + barge-in state machine + local TTS. 430-utterance public ASR benchmark; real-time regressions cut EOT latency `1100→420 ms`, barge-in P50 `1500→420 ms`, and decode RTF `0.94→0.46`. |
| [**AMuCS Affect Fusion**](https://github.com/szaaaaaa/AmuCS-multimodal-affect-fusion) | Multimodal Time-Series Modeling | Registry-driven PyTorch framework aligning 5 Hz CLIP video, async KM events, and 60 Hz telemetry. 216-run sweep across 9 architectures (EFT/MFT/LFT/CMA/InfoNCE/TCN) with cross-subject generalization analysis vs. XGBoost. |
| [**C_manager**](https://github.com/szaaaaaa/C_manager) | Rust + Local LLM Desktop System | Dual-worker NTFS MFT disk scanner in Rust + Tauri 2, paired with local `llama.cpp` (GGUF + GBNF structured output) and multi-turn evidence-grounded web search. |
| [**MambaResearch**](https://github.com/szaaaaaa/MambaResearch) | MCP Research Workbench Plugin | Standalone Windows x64 Codex plugin packaging 5 MCP servers, in-process ASGI, inline HTML MCP Apps UI, and reproducible experiment workflows (46 automated checks). |

<details>
<summary><b>Benchmark Peek — MambaVoiceLab 4-Engine Public ASR Trade-off (430 utterances)</b></summary>

| ASR Engine | AISHELL-1 CER | WenetSpeech CER | LibriSpeech WER | RTF | Utterance P95 |
|---|---:|---:|---:|---:|---:|
| Whisper base | 22.79% | 26.88% | 8.04% | 0.040 | 328 ms |
| SenseVoice-Small | 6.61% | 7.60% | 5.80% | **0.032** | **218 ms** |
| Whisper large-v3-turbo | 9.14% | 11.15% | 4.69% | 0.047 | 271 ms |
| Qwen3-ASR 0.6B | **2.81%** | **4.79%** | **4.46%** | 0.143 | 927 ms |

<sub>Full methodology & reproducible scripts in <a href="https://github.com/szaaaaaa/MambaVoiceLab/blob/main/docs/experiments/2026-12-02-public-asr-benchmark.md">MambaVoiceLab / public-asr-benchmark</a>.</sub>

</details>

### Tech Stack
- **Speech & Audio**: `Silero VAD` · `FunASR` · `faster-whisper` · `SenseVoice` · `Qwen3-ASR/TTS` · `MeloTTS` · `PyAnnote` · `ReDimNet2`
- **ML & Inference**: `PyTorch` · `vLLM` · `ONNX Runtime` · `CTranslate2` · `llama.cpp (GGUF/GBNF)` · `scikit-learn` · `XGBoost`
- **Engineering**: `Python` · `TypeScript` · `Rust` · `FastAPI` · `WebSocket` · `Docker` · `Redis Streams` · `pytest`

### Activity
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/szaaaaaa/szaaaaaa/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/szaaaaaa/szaaaaaa/output/github-contribution-grid-snake.svg" />
  <img alt="github-contribution-grid-snake" src="https://raw.githubusercontent.com/szaaaaaa/szaaaaaa/output/github-contribution-grid-snake.svg" />
</picture>

---
<sub>Email: `ziangshi34@gmail.com` · Open to Speech Algorithm Engineering / Real-Time Voice Interaction & Inference roles.</sub>
