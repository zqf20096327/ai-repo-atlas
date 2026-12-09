# DenisovAV/flutter_edge_ai

⭐ 673 · Dart · MIT · 推送 2026-12-08 · [GitHub](https://github.com/DenisovAV/flutter_edge_ai) · [官网](https://flutteredge.ai) · 组织维护

**为 Flutter 应用提供端侧 LLM 推理的分包生态**

一组 Dart pub 包：核心包负责模型安装与引擎注册，推理能力通过可选引擎包接入 LiteRT-LM、MediaPipe、llama.cpp、ONNX Runtime 及操作系统内置模型（Gemini Nano、Apple Foundation Models 等），支持文本、视觉、音频、function calling、embeddings、RAG 与语音，无需服务器或云端。另有向量存储（SQLite/Qdrant）、Agent 技能、Genkit 集成包，以及 litetune 微调工具生成可加载的模型文件。架构上按需选包，应用只携带所用部分。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多引擎包接入 LiteRT-LM、MediaPipe、llama.cpp、ONNX Runtime 与 OS 内置模型
- 端侧 embeddings 与 RAG，提供 sqlite-vec、Qdrant Edge 等向量存储包
- 语音包提供 STT、TTS 与 VoiceSession 语音循环
- litetune 工具将 Gemma、Qwen 等小模型微调为 .litertlm 或 ONNX GenAI 格式

## 适用场景

- 在 Flutter 应用中离线运行 LLM，无需自建服务端
- 为移动/桌面/网页应用添加端侧 RAG 问答
- 给 Flutter 应用加入语音对话或 Agent 工具调用能力

## 场景标签

`推理引擎` `RAG` `语音合成` `微调` · 领域:内容生成

## 证据(README 行号)

> L6: On-device AI for Flutter on Android, iOS, Web, macOS, Windows and Linux. Run any
> L26: |`flutter_edge_ai`|Core: model installation, the engine registry, sessions and chat. Required by every package exce
> L28: |`flutter_edge_ai_litertlm`|LiteRT-LM (`.litertlm`) through `dart:ffi` on the five native platforms plus web; CPU, 

## 星数曲线

```mermaid
xychart-beta
    title "DenisovAV/flutter_edge_ai 星数(近 18 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09"]
    y-axis "stars" 656 --> 674
    line [657, 658, 660, 661, 662, 664, 667, 670, 671, 670, 671, 670, 669, 668, 670, 671, 673, 673]
```

2026-11-10 657 → 2026-12-09 673（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `39403e376b63` · [字段定义](../../DATASET.md)*
