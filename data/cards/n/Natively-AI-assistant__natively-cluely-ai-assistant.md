# Natively-AI-assistant/natively-cluely-ai-assistant

⭐ 3,460 · JavaScript · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/Natively-AI-assistant/natively-cluely-ai-assistant) · [官网](https://heynatively.com) · 组织维护

**本地运行的 AI 会议助手与面试 Copilot 桌面应用**

面向会议与面试场景的桌面应用：从本机录制系统声音与麦克风，实时转写并生成会议纪要、行动项与跟进邮件草稿；面试模式通过屏幕悬浮层给出回答，支持隐身模式避开屏幕共享。内置 9 种场景 persona，本地 RAG 用 SQLite 向量检索历史会议。语音识别采用端上 ONNX 模型（Moonshine/Whisper/Parakeet）；可配 Ollama 完全离线，或 BYOK 接入自有 API，也可订阅 Natively 托管服务。提供 macOS（Homebrew）与 Windows 安装包，个人非商业使用免费。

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

- 端上语音识别（Moonshine/Whisper/Parakeet ONNX 模型，CoreML/Metal/DirectML 加速）
- 支持 Ollama 本地模型实现完全离线运行，数据存于本机
- 本地 RAG 记忆（SQLite 向量检索）与 9 种内置场景 persona
- 隐身模式：对屏幕共享、Dock、任务栏隐藏

## 适用场景

- Zoom/Meet/Teams 会议中无 bot 记录并生成纪要与行动项
- 技术面试中实时获取编码与系统设计题回答
- 完全离线环境下转写并整理讲座笔记
- 跨历史会议提问（如某人上周关于某话题的发言）

## 场景标签

`AI 助手` `语音识别` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: # Natively — AI Interview Copilot & Meeting Assistant
> L90: Natively is a full AI meeting note taker too, in the same app. It records the call from your own computer (your mic
> L120: - **Local Whisper STT (On-Device):** 100% on-device speech-to-text using optimized ONNX models (Moonshine-tiny, Mo

## 星数曲线

```mermaid
xychart-beta
    title "Natively-AI-assistant/natively-cluely-ai-assistant 星数(近 26 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 3036 --> 3498
    line [3074, 3213, 3236, 3261, 3278, 3287, 3291, 3305, 3316, 3325, 3336, 3346, 3353, 3360, 3366, 3369, 3388, 3397, 3403, 3405, 3410, 3419, 3427, 3437, 3455, 3460]
```

2026-11-06 3,074 → 2026-12-06 3,460（+386）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `1b0d4ef2de2f` · [字段定义](../../DATASET.md)*
