# mobitouchOS/mt_llmkit

⭐ 16 · Dart · MIT · 推送 2026-11-25 · [GitHub](https://github.com/mobitouchOS/mt_llmkit) · [官网](https://mobitouch.net/) · 组织维护

**Flutter 移动端 LLM 工具包：本地 GGUF 推理与云端 API 统一接入**

面向 Flutter 开发者的 LLM 应用工具包。通过 llamadart（封装 llama.cpp）在 Android/iOS 设备端运行量化 GGUF 模型，提供 isolate/in-process 两种后端、流式生成、结构化输出、工具调用、会话历史持久化与性能指标；同时为 OpenAI、Gemini、Claude、Mistral 四个云端提供商提供统一的 AIChatProvider 接口。多模态视觉模型支持需主模型与 mmproj 投影器两个 GGUF 文件。安装通过 pubspec.yaml 引入并运行 flutter pub get；iOS 要求 16.4+ 与 Swift Package Manager，Flutter 最低 3.38.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 设备端运行量化 GGUF 模型，无需联网
- 本地/云端统一接口：四家云服务商共享同一 API 表面
- 支持流式生成、JSON schema 约束的结构化输出与工具调用
- 多模态视觉模型（Gemma 3、Qwen 2.5 VL、LLaVA、SmolVLM）图文联合推理

## 适用场景

- 在移动应用中离线运行本地 LLM 对话功能
- 一套代码在 OpenAI/Gemini/Claude/Mistral 之间切换云端后端
- 构建移动端本地 RAG 流水线
- 在手机上做图片理解（OCR、文档识别）应用

## 场景标签

`RAG` `多模态` `推理引擎` · 领域:知识与检索

## 证据(README 行号)

> L9: A Flutter plugin for running Large Language Models (LLMs) locally on Android and iOS using llamadart (which wraps ll
> L308: `mt_llmkit` includes a unified `AIChatProvider` interface for four cloud LLM providers. All providers share the sa

## 星数曲线

```mermaid
xychart-beta
    title "mobitouchOS/mt_llmkit 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-31"]
    y-axis "stars" 14 --> 17
    line [15, 16, 16]
```

2026-12-02 15 → 2026-12-31 16（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `060f56385262` · [字段定义](../../DATASET.md)*
