# DenisovAV/flutter_edge_ai

⭐ 681 · Dart · MIT · 推送 2026-12-31 · [GitHub](https://github.com/DenisovAV/flutter_edge_ai) · [官网](https://flutteredge.ai) · 组织维护

**Flutter 端侧 AI 插件集：在多平台运行 LLM、RAG 与语音**

面向 Flutter 开发者的端侧 AI 插件族：核心包负责模型安装、引擎注册、会话与聊天，各运行时（LiteRT-LM、MediaPipe、llama.cpp、ONNX Runtime、系统自带模型）与嵌入、RAG、SQLite/Qdrant 向量存储、语音、Agent 技能、诊断均为独立可选包，应用只打包所用部分。支持文本、视觉、音频、function calling、embeddings、RAG 与语音，不依赖服务器或云端。通过 pub.dev 分发，提供示例应用、codelabs 与文档站点。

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

- 多引擎注册机制：LiteRT-LM、llama.cpp、ONNX Runtime、MediaPipe 及系统自带模型（Gemini Nano/Apple Foundation Models 等）
- 端侧 RAG：嵌入 profile、过滤与 sqlite-vec/Qdrant Edge 向量存储
- Agent 技能包支持模型自动选取并运行 SKILL.md、JS、原生 intent 与 MCP 工具
- genkit_hybrid 提供端侧与云端模型的统一路由策略

## 适用场景

- 在 Flutter 应用中离线运行本地 LLM，不依赖云服务
- 为移动应用构建端侧 RAG 知识问答
- 在应用内加入语音交互与 function calling 能力
- 用 litetune 微调自有模型并导出为可加载格式

## 场景标签

`语音合成` `RAG` `推理引擎` `微调` · 领域:内容生成

## 证据(README 行号)

> L6: On-device AI for Flutter on Android, iOS, Web, macOS, Windows and Linux. Run any
> L17: The core package is small: it installs models and hands them to engines. Every
> L26: |`flutter_edge_ai`|Core: model installation, the engine registry, sessions and chat. Required by every package exce

## 星数曲线

```mermaid
xychart-beta
    title "DenisovAV/flutter_edge_ai 星数(近 16 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-31", "2027-01-02"]
    y-axis "stars" 670 --> 683
    line [671, 673, 674, 675, 674, 675, 676, 677, 678, 679, 678, 679, 681, 682, 681, 681]
```

2026-12-04 671 → 2027-01-02 681（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `24969f7d0529` · [字段定义](../../DATASET.md)*
