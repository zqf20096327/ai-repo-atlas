# lucca3447/OpenAmadeus

⭐ 21 · Python · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/lucca3447/OpenAmadeus) · [官网](https://www.openamadeus.tech/) · 个人维护

**本地运行的牧濑红莉 AI 桌面语音视觉伴侣**

致敬《命运石之门0》Amadeus 系统的开源桌面伴侣（Electron+React+FastAPI），支持 PT-BR/EN/JA 三语语音与视觉交互。核心机制：单文件 sqlite-vec ACID 记忆与关联图 RAG、PAD+Rapport 情绪状态、4 层 60 FPS 头像引擎（Living 2.5D/Live2D/3D VRM）、全双工语音（sherpa-onnx 唤醒词、faster-whisper STT、Qwen3-TTS 等多级 TTS）、屏幕/摄像头感知与审批式 MCP 工具。提供三个隔离人格与 Character Cards V2/V3 导入导出。不捆绑任何版权资产与 Live2D SDK 二进制。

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

- 单文件 sqlite-vec 记忆库，含关联图 RAG 与双时序信念
- 4 层行为头像引擎：Living 2.5D、Live2D 沙箱、3D VRM（WIP）
- 全双工语音管线：唤醒词、DuplexTurn Nano 语义断句、多级 TTS
- 零 VRAM 头像方案，支持 Ollama/LM Studio/llama.cpp 本地模型自动发现

## 适用场景

- 在本地 PC 上运行一个有持续记忆与情绪的三语语音伴侣
- 用自带 Live2D/VRM 模型搭建桌面虚拟形象交互
- 通过屏幕与摄像头感知让助手了解当前工作上下文

## 场景标签

`语音合成` `RAG` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L19: > **An open-source, non-commercial *Steins;Gate 0* fan tribute** that brings the **Amadeus System** to your desktop
> L52: - **Local NVIDIA GPU:** Runs isolated local `Qwen3-TTS 1.7B` (CUDA 12.8 / CUDA Graphs), optional `RVC v2` timbre co
> L107: - **Single-File ACID Memory (`sqlite-vec`), `MemGuard` & Associative Graph RAG:** Memory embeddings (`Xenova/multi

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `db0c63f562d5` · [字段定义](../../DATASET.md)*
