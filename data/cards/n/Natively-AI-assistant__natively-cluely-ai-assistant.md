# Natively-AI-assistant/natively-cluely-ai-assistant

⭐ 3,419 · TypeScript · NOASSERTION · 推送 2026-11-30 · [GitHub](https://github.com/Natively-AI-assistant/natively-cluely-ai-assistant) · [官网](https://natively.software) · 组织维护

**面试/会议 AI 助手：实时转录并现场生成应答**

面向会议与面试场景的桌面 AI 助手，提供实时转录（本地 Whisper/Moonshine/Parakeet ONNX 模型与 Apple Speech）、滚动上下文、屏幕截图分析、自动应答、本地 RAG 记忆与 9 种内置场景模式。支持自带 API key、本地 Ollama 模型或付费内置方案，数据存储在本机。提供 stealth 隐藏模式。macOS 与 Windows 提供 Homebrew 与安装包分发，含付费计划与个人免费使用条款。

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

- 本地 on-device 语音转写：Moonshine/Whisper/Parakeet 等 ONNX 模型，CoreML/Metal/DirectML 加速
- 系统音频与麦克风双通道转录，支持 25 种语言
- 本地 RAG 记忆（SQLite 向量检索）与自选 embeddings/rerankers
- 9 种内置场景模式及自定义 overlay 按钮

## 适用场景

- 面试时实时获取应答与系统设计图示
- 会议中生成纪要、待办清单与追问
- 课上或研讨会录制并做基于文件的问答
- 本地离线环境下完成会议转录与问答

## 场景标签

`AI 助手` `RAG` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L3: # Natively — AI Interview Copilot & Meeting Assistant
> L103: - **Local Whisper STT (On-Device):** 100% on-device speech-to-text using optimized ONNX models (Moonshine-tiny, Mo
> L122: - **Fully Offline, If You Want It:** Rather nothing left your machine? Run Natively 100% offline with local Ollama

## 星数曲线

```mermaid
xychart-beta
    title "Natively-AI-assistant/natively-cluely-ai-assistant 星数(近 26 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02"]
    y-axis "stars" 3040 --> 3453
    line [3126, 3134, 3140, 3149, 3074, 3213, 3236, 3261, 3278, 3287, 3291, 3305, 3316, 3325, 3336, 3346, 3353, 3360, 3366, 3369, 3388, 3397, 3403, 3405, 3410, 3419]
```

2026-10-30 3,126 → 2026-12-02 3,419（+293）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `1e6b1e3a60f9` · [字段定义](../../DATASET.md)*
