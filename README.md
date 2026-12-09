### Hi, I'm Ziang Shi (石子昂)

**Speech Algorithm & AI Systems Engineer** · MSc Scientific & Data Intensive Computing @ UCL  
专注实时语音交互链路、全双工语音 Agent、推理并发优化与可复现评测体系。

#### What I Work On
- **Real-Time & Full-Duplex Speech**: Streaming ASR, VAD, causal turn-taking, barge-in / backchannel state machines, audio DSP, and local TTS.
- **Inference & Production Quality**: Single-GPU pipeline concurrency, latency/throughput/cost trade-offs, module ablation, and online regression debugging.
- **Multimodal & Edge Systems**: Mixed-rate temporal modeling in PyTorch, local inference (`vLLM`, `ONNX Runtime`, `llama.cpp`), and reproducible benchmarking.

#### Featured Projects

| Project | Focus | Highlights |
|---|---|---|
| [**MambaVoiceLab**](https://github.com/szaaaaaa/MambaVoiceLab) | Full-Duplex Local Voice Agent & Benchmark | Streaming ASR + `CausalTurnGRU` turn-taking + barge-in state machine + local TTS. 430-utterance public ASR benchmark (Qwen3-ASR / SenseVoice / Whisper); real-time regressions cut EOT latency `1100→420 ms`, barge-in P50 `1500→420 ms`, and decode RTF `0.94→0.46`. |
| [**AMuCS Affect Fusion**](https://github.com/szaaaaaa/AmuCS-multimodal-affect-fusion) | Multimodal Time-Series Modeling | Registry-driven PyTorch framework aligning 5 Hz CLIP video, async KM events, and 60 Hz telemetry. 216-run sweep across 9 architectures (EFT/MFT/LFT/CMA/InfoNCE/TCN) with cross-subject generalization analysis vs. XGBoost. |
| [**C_manager**](https://github.com/szaaaaaa/C_manager) | Rust + Local LLM Desktop System | Dual-worker NTFS MFT disk scanner in Rust + Tauri 2, paired with local `llama.cpp` (GGUF + GBNF structured output) and multi-turn evidence-grounded web search. |
| [**MambaResearch**](https://github.com/szaaaaaa/MambaResearch) | MCP Research Workbench Plugin | Standalone Windows x64 Codex plugin packaging 5 MCP servers, in-process ASGI, inline HTML MCP Apps UI, and reproducible experiment workflows (46 automated checks). |

#### Tech Stack
- **Speech & Audio**: `Silero VAD` · `FunASR` · `faster-whisper` · `SenseVoice` · `Qwen3-ASR/TTS` · `MeloTTS` · `PyAnnote` · `ReDimNet2`
- **ML & Inference**: `PyTorch` · `vLLM` · `ONNX Runtime` · `CTranslate2` · `llama.cpp (GGUF/GBNF)` · `scikit-learn` · `XGBoost`
- **Engineering**: `Python` · `TypeScript` · `Rust` · `FastAPI` · `WebSocket` · `Docker` · `Redis Streams` · `pytest`

#### Contact
- Email: `ziangshi34@gmail.com`
- Open to **Speech Algorithm Engineering / Real-Time Voice Interaction & Inference** roles.
