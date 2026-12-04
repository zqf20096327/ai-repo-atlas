# Natively-AI-assistant/natively-cluely-ai-assistant

⭐ 3,437 · JavaScript · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/Natively-AI-assistant/natively-cluely-ai-assistant) · [官网](https://natively.software) · 组织维护

**开源本地会议与面试 AI 助手，实时转录并生成回答**

Source-available 的桌面应用（macOS 12+、Windows 10/11），覆盖会议与面试场景：实时转录（本地 ONNX Whisper/Moonshine/Parakeet STT 与 Apple Speech）、滚动上下文与本地 SQLite RAG 记忆、屏幕截图分析、9 种内置模式（技术面试/销售/讲座等）、隐形模式（对屏幕共享隐藏）、笔记面板与连接器导出（Gmail/Slack/Notion 等）。开箱内置免费试用与付费计划，也可自带 API key 或本地 Ollama 离线运行。README 宣称对标 Cluely、Final Round AI 等付费产品。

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

- 本地端 STT：ONNX 模型（Moonshine/Whisper/distil/Parakeet，25 语言），CoreML/Metal/DirectML 硬件加速
- 本地 RAG 记忆：SQLite 向量搜索历史会议，嵌入与重排模型可自选
- 9 种内置模式（persona）与自定义 overlay 按钮
- 隐形模式：对屏幕共享、Dock、任务栏隐藏进程

## 适用场景

- 面试时实时获取回答与系统设计图示
- 会议实时转录并生成 AI 笔记与待办清单
- 完全离线使用本地模型记录与问答
- 课后讲座录制与文件内问答（Seminar 模式）

## 场景标签

`AI 助手` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L3: # Natively — AI Interview Copilot & Meeting Assistant
> L103: - **Local Whisper STT (On-Device):** 100% on-device speech-to-text using optimized ONNX models (Moonshine-tiny, Mo
> L118: - **Local RAG Memory:** We embed your meetings locally using SQLite vector search so you can ask, "What did John s
> L122: - **Fully Offline, If You Want It:** Rather nothing left your machine? Run Natively 100% offline with local Ollama

## 星数曲线

```mermaid
xychart-beta
    title "Natively-AI-assistant/natively-cluely-ai-assistant 星数(近 26 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 3038 --> 3473
    line [3140, 3149, 3074, 3213, 3236, 3261, 3278, 3287, 3291, 3305, 3316, 3325, 3336, 3346, 3353, 3360, 3366, 3369, 3388, 3397, 3403, 3405, 3410, 3419, 3427, 3437]
```

2026-11-01 3,140 → 2026-12-04 3,437（+297）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `18991f7b1fe1` · [字段定义](../../DATASET.md)*
