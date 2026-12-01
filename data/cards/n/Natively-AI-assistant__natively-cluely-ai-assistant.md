# Natively-AI-assistant/natively-cluely-ai-assistant

⭐ 3,410 · TypeScript · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/Natively-AI-assistant/natively-cluely-ai-assistant) · [官网](https://natively.software) · 组织维护

**开源 AI 会议与面试助手：本地转录并实时生成应答**

面向会议与面试场景的桌面 AI 助手，提供实时双通道转录（系统音频+麦克风）、会议纪要、屏幕截图分析、实时生成应答与隐形悬浮窗。本地 Whisper/ONNX 模型做语音识别，本地 SQLite 向量检索做 RAG 记忆，支持自带 API key 或本地模型，数据存储在本机。支持 macOS 12+ 与 Windows 10/11，个人/非商业用途免费，商业用途需付费计划。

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

- 本地 Whisper/Moonshine/Parakeet ONNX 模型语音转写（CoreML/DirectML/CPU 加速）
- 支持接入自有 LLM key 或本地 Ollama 模型，可完全离线运行
- 9 种内置模式（面试、销售、讲座等）与自定义悬浮按钮
- 本地 RAG 记忆与 PDF/DOCX/TXT 实时上下文参考

## 适用场景

- 面试时实时获取编码与系统设计问题的应答
- 会议中自动生成纪要并事后检索历史发言
- 讲座场景记录并基于文件做问答
- 通过连接器把笔记发送到 Gmail、Slack、Notion

## 场景标签

`AI 助手` `RAG` `语音识别` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L3: # Natively — AI Interview Copilot & Meeting Assistant
> L103: - **Local Whisper STT (On-Device):** 100% on-device speech-to-text using optimized ONNX models (Moonshine-tiny, Mo
> L122: - **Fully Offline, If You Want It:** Rather nothing left your machine? Run Natively 100% offline with local Ollama

## 星数曲线

```mermaid
xychart-beta
    title "Natively-AI-assistant/natively-cluely-ai-assistant 星数(近 27 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 3041 --> 3443
    line [3117, 3126, 3134, 3140, 3149, 3074, 3213, 3236, 3261, 3278, 3287, 3291, 3305, 3316, 3325, 3336, 3346, 3353, 3360, 3366, 3369, 3388, 3397, 3403, 3405, 3410, 3410]
```

2026-10-29 3,117 → 2026-12-01 3,410（+293）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `d2542f7bfa55` · [字段定义](../../DATASET.md)*
