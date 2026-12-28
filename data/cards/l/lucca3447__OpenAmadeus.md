# lucca3447/OpenAmadeus

⭐ 21 · Python · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/lucca3447/OpenAmadeus) · [官网](https://www.openamadeus.tech/) · 个人维护

**在桌面本地运行 Steins;Gate 0 Amadeus 风格多模态 AI 陪伴**

开源的《命运石之门0》同人致敬桌面应用，重建 Amadeus 系统：三语种（PT-BR/EN/JA）语音与视觉陪伴，再现牧濑红莉栖人格。机制包括基于 sqlite-vec 的单文件情景混合 RAG 记忆、PAD+Rapport 情绪状态、低延迟三语语音合成、4 层 60 FPS 行为化 Avatar Studio（2.5D/Live2D/3D VRM）、屏幕/摄像头/文档感知、审批门控 MCP 工具。面向想在自己 PC 上运行本地陪伴角色的爱好者和粉丝。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个隔离人格，支持 Character Cards V2/V3 导入导出
- 单文件 sqlite-vec ACID 记忆与情景混合 RAG
- 4 层行为化 Avatar Studio：2.5D WebGL2、Live2D、3D VRM 三种可插拔舞台
- 4 级语音级联（Qwen3-TTS/Kokoro ONNX/Edge-TTS/Web Speech API）与 faster-whisper 离线 STT

## 适用场景

- 在桌面运行本地 AI 陪伴角色进行语音对话
- 自带本地 Live2D 模型或 VRM 头像接入陪伴应用
- 低配 CPU 笔记本或 NVIDIA GPU 上按硬件分层运行

## 场景标签

`语音合成` `语音识别` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L19: > **An open-source, non-commercial *Steins;Gate 0* fan tribute** that brings the **Amadeus System** to your desktop
> L35: Rather than wrapping a generic chatbot in a skin, OpenAmadeus pairs **canon-faithful personality design** with real
> L106: - **Unified LLM Connection Registry:** Official `openai` + `google-genai` 2-codec adapter, priority-ordered connec

## 星数曲线

```mermaid
xychart-beta
    title "lucca3447/OpenAmadeus 星数(近 12 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-12", "2026-12-12", "2026-12-13", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-27", "2026-12-28"]
    y-axis "stars" 2 --> 22
    line [3, 6, 7, 10, 11, 14, 15, 17, 18, 19, 21, 21]
```

2026-11-07 3 → 2026-12-28 21（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `81acfad4cb31` · [字段定义](../../DATASET.md)*
