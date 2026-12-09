## 石子昂（Ziang Shi）

**中文** · [English](https://github.com/szaaaaaa/szaaaaaa/blob/main/README.en.md)

**语音算法工程 / AI 系统开发** · 伦敦大学学院（UCL）硕士（MSc Scientific & Data Intensive Computing）  
专注实时语音交互链路、全双工语音 Agent、推理并发优化与可复现评测体系。

> **工程原则**
> - *先量化再优化；一旦质量回归，果断止损回滚。*
> - *语音交互里每一百毫秒都能被感知——在消费级 GPU 上追求 500ms 级全双工轮次响应。*

### 代表项目

| 项目 | 方向 | 核心亮点 |
|---|---|---|
| [**MambaVoiceLab**](https://github.com/szaaaaaa/MambaVoiceLab) | 全双工本地语音 Agent 与评测 | 串联流式 ASR、`CausalTurnGRU` 轮次判停、打断/附和状态机与本地 TTS。完成 430 段公开语料四引擎 ASR 基准；实时回归优化将 EOT 延迟由 `1100→420 ms`、打断 P50 由 `1500→420 ms`、解码 RTF 由 `0.94→0.46`。 |
| [**AMuCS Affect Fusion**](https://github.com/szaaaaaa/AmuCS-multimodal-affect-fusion) | 多模态时序建模与消融框架 | 注册表驱动的 PyTorch 框架，对齐 5 Hz CLIP 视频、异步键鼠事件与 60 Hz 遥测流。覆盖 9 种架构（EFT/MFT/LFT/CMA/InfoNCE/多尺度卷积）共 216 组实验，并完成跨被试泛化与 XGBoost 基线对比分析。 |
| [**C_manager**](https://github.com/szaaaaaa/C_manager) | Rust + 本地大模型桌面工具 | 基于 Rust + Tauri 2 实现双线程 NTFS MFT 磁盘扫描，结合本地 `llama.cpp`（GGUF + GBNF 结构化约束）与多轮联网检索实现带原始引用校验的文件释义。 |
| [**MambaResearch**](https://github.com/szaaaaaa/MambaResearch) | MCP 科研工作台插件 | 面向 Codex App 的 Windows x64 独立插件包，集成 5 个 MCP 服务、进程内 ASGI、单文件内联 HTML 界面与可复现实验流程（46 项自动化回归检查）。 |

### 技术栈
- **语音与交互**：`Silero VAD` · `FunASR` · `faster-whisper` · `SenseVoice` · `Qwen3-ASR/TTS` · `MeloTTS` · `PyAnnote` · `ReDimNet2`
- **模型与推理**：`PyTorch` · `vLLM` · `ONNX Runtime` · `CTranslate2` · `llama.cpp (GGUF/GBNF)` · `scikit-learn` · `XGBoost`
- **工程开发**：`Python` · `TypeScript` · `Rust` · `FastAPI` · `WebSocket` · `Docker` · `Redis Streams` · `pytest`

### 贡献动态
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/szaaaaaa/szaaaaaa/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/szaaaaaa/szaaaaaa/output/github-contribution-grid-snake.svg" />
  <img alt="github-contribution-grid-snake" src="https://raw.githubusercontent.com/szaaaaaa/szaaaaaa/output/github-contribution-grid-snake.svg" />
</picture>

---
<sub>邮箱：`ziangshi34@gmail.com` · 关注语音算法工程、实时语音交互与推理优化相关机会。</sub>
