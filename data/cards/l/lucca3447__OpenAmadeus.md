# lucca3447/OpenAmadeus

⭐ 19 · Python · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/lucca3447/OpenAmadeus) · [官网](https://www.openamadeus.tech/) · 个人维护

**给《命运石之门0》粉丝的本地多模态 AI 伴生桌面应用**

以 Amadeus System 为灵感的开源桌面伴生应用：Electron 外壳 + Python FastAPI sidecar，提供三个记忆隔离的人格切换、双时态混合 RAG 记忆（SQLite WAL + FTS5 + ChromaDB）、PAD 情感状态、三语 TTS 级联与离线 STT、屏幕/摄像头视觉感知，以及需人工审批的 MCP 工具。默认带程序化全息形象，不内置版权素材，支持云 LLM 或本地离线模拟器，CPU 笔记本可开箱运行，Windows x64 提供打包，其他平台可从源码运行。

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

- 3 个记忆/会话/情感状态隔离的 Astro 范围人格
- 双时态混合 RAG 与 PAD+Rapport 连续情感状态
- 4 级 TTS 级联（Qwen3-TTS / Kokoro ONNX / Edge-TTS / Web Speech）自动故障转移
- Silero VAD 唤醒词、免提语音与离线 faster-whisper STT

## 适用场景

- 在桌面本地运行一个带持久记忆的三语语音 AI 伴生角色
- 探索多模态 agent、混合记忆与低延迟语音管线的开发者参考
- 隐私敏感场景下用本地模型替代云端伴生服务

## 场景标签

`语音合成` `RAG` `语音识别` `多模态` · 领域:内容生成

## 证据(README 行号)

> L16: > **An open-source, non-commercial *Steins;Gate 0* fan tribute** that brings the **Amadeus System** to your desktop
> L42: **Who it is for:** *Steins;Gate* fans who want an interactive, privacy-respecting Amadeus companion on their deskto
> L74: - **Cognitive Core, Bitemporal Hybrid RAG & 3D PAD Affect**: 4-block RAM Core Memory, sleep-time consolidation work

## 星数曲线

```mermaid
xychart-beta
    title "lucca3447/OpenAmadeus 星数(近 12 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-12", "2026-12-12", "2026-12-13", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-25"]
    y-axis "stars" 2 --> 20
    line [4, 3, 6, 7, 10, 11, 14, 15, 17, 18, 19, 19]
```

2026-11-01 4 → 2026-12-25 19（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `b94c83ef63ba` · [字段定义](../../DATASET.md)*
