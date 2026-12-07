# Natively-AI-assistant/natively-cluely-ai-assistant

⭐ 3,464 · JavaScript · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/Natively-AI-assistant/natively-cluely-ai-assistant) · [官网](https://heynatively.com) · 组织维护

**开源 AI 会议助手与面试 copilot，本地转录与笔记**

桌面应用，实时转录会议与面试音频并在悬浮层给出回答，同时作为无 bot 的 AI 会议笔记工具：录制本机音频、生成总结、行动项与跟进邮件草稿，支持 Zoom/Google Meet/Teams。语音识别在本地运行（ONNX 模型、Apple Speech），LLM 可走内置套餐、自带 API key 或本地 Ollama；本地 RAG 用 SQLite 向量检索历史会议。macOS 12+ 或 Windows 10/11，30 分钟免费试用，付费套餐自 $8/月起，源码可见。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 Whisper/Moonshine/Parakeet STT，支持 CoreML/Metal/DirectML 加速
- 本地 RAG 记忆与可选 embeddings/rerankers（Gemini/OpenAI/Voyage/Jina/本地）
- 9 种内置模式 persona 与 29 种笔记模板（部分为 Pro）
- 隐身模式：对屏幕共享、Dock、任务栏隐藏

## 适用场景

- 面试中实时获取回答与系统设计图示
- 会议结束后自动生成笔记、行动项与跟进邮件
- 跨历史会议提问并导出 Markdown/PDF 等格式
- 完全离线运行以满足数据不出本机的需求

## 场景标签

`AI 助手` `RAG` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L90: Natively is a full AI meeting note taker too, in the same app. It records the call from your own computer (your mic
> L120: - **Local Whisper STT (On-Device):** 100% on-device speech-to-text using optimized ONNX models (Moonshine-tiny, Mo
> L135: - **Local RAG Memory:** We embed your meetings locally using SQLite vector search so you can ask, "What did John s

## 星数曲线

```mermaid
xychart-beta
    title "Natively-AI-assistant/natively-cluely-ai-assistant 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 3035 --> 3503
    line [3074, 3213, 3236, 3261, 3278, 3287, 3291, 3305, 3316, 3325, 3336, 3346, 3353, 3360, 3366, 3369, 3388, 3397, 3403, 3405, 3410, 3419, 3427, 3437, 3455, 3460, 3464]
```

2026-11-07 3,074 → 2026-12-07 3,464（+390）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `99065f24d814` · [字段定义](../../DATASET.md)*
