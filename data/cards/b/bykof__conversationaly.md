# bykof/conversationaly

⭐ 14 · Rust · MIT · 推送 2026-12-17 · [GitHub](https://github.com/bykof/conversationaly) · 个人维护

**本地优先的 AI 会议助手：录制、实时转写并生成会议纪要**

基于 Tauri 的桌面应用（Rust 核心 + Next.js 前端），捕获麦克风与系统音频，通过 transcribe.cpp 支持多家族共 87 个本地转写模型流式生成实时字幕，内置 llama.cpp sidecar 本地运行 Gemma 4 生成摘要，也可接入 Ollama、Claude、Groq、OpenRouter、OpenAI 等 OpenAI 兼容端点。支持自定义摘要模板、说话人分离（最多四路）、会议开始提醒。数据存于本地 SQLite。无账号、无遥测；云转写与云摘要为可选功能。预装包未签名，首次启动需放行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 87 个本地转写模型可选，覆盖 Whisper、Parakeet、Nemotron、GigaAM、Canary、Qwen3-ASR 等家族
- 内置 llama-helper sidecar 本地运行 Gemma 4 生成摘要，无需 Ollama
- GPU 加速支持 Metal、CUDA、Vulkan、ROCm
- 自定义摘要模板与最多四路说话人分离

## 适用场景

- 会议时录制并实时生成转写与团队格式纪要
- 对已有音频文件离线转写或换模型重转写
- 在不联网/不上传音频的前提下做本地会议记录

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L5:  Live transcripts and meeting notes on your own computer
> L51: - **Built-in AI, no Ollama required** — a bundled `llama-helper` sidecar runs Gemma 4 locally for summaries, and ca
> L115: A single Tauri application: a Rust core (audio capture, transcription, storage, summary orchestration) and a Next.

## 星数曲线

```mermaid
xychart-beta
    title "bykof/conversationaly 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-07", "2026-12-18", "2026-12-29"]
    y-axis "stars" 10 --> 15
    line [11, 12, 13, 14, 14]
```

2026-11-30 11 → 2026-12-29 14（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `a179a7721c1f` · [字段定义](../../DATASET.md)*
