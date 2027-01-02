# diasgarcia/thoth

⭐ 3 · Rust · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/diasgarcia/thoth) · [官网](https://thoth.diasgarcia.com) · 个人维护

**Windows 本地会议录音转写工具，生成 Obsidian 笔记**

以 Rust 编写的本地优先 CLI 工具：通过 WASAPI 双轨同时录制麦克风与系统音频，用 whisper.cpp（CUDA/CPU）配合 Silero VAD 在 GPU 上转写，再由本地 Ollama 或 OpenAI 兼容 API（DeepSeek/OpenAI/Groq/OpenRouter）生成带 YAML frontmatter、要点、行动项与校验 wikilinks 的 Obsidian 笔记。提供交互式控制中心（thoth ui）与安装包形式分发，Express 安装自动检测 GPU 并下载 whisper-cli、ffmpeg 及模型。仅支持 Windows 平台。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- WASAPI 双轨录制麦克风与系统回环音频，重采样至 16kHz 单声道
- whisper.cpp GPU 转写 + Silero VAD 生成说话人时间线
- 生成 Obsidian 笔记：YAML frontmatter、要点、行动项、校验的 wikilinks
- 本地 ollama serve 离线运行或接入 OpenAI 兼容云 API

## 适用场景

- 会议通话后台录音并自动转写为会议纪要
- 离线环境下用本地 LLM 处理转写生成笔记
- 将通话记录沉淀进 Obsidian 知识库形成图谱

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L11:  Local-first Windows call recorder, GPU transcriber (<code>whisper.cpp</code> + Silero VAD),
> L47: - **GPU transcription + VAD:** runs `whisper-cli` (CUDA or CPU) with Silero VAD for clean speaker timelines.
> L48: - **Obsidian-native notes:** generates YAML frontmatter, `Key Points`, `Decisions`, `Action Items`, reusable tags (

## 星数曲线

```mermaid
xychart-beta
    title "diasgarcia/thoth 星数(近 2 点)"
    x-axis ["2026-12-20", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-20 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `81ffc0257849` · [字段定义](../../DATASET.md)*
