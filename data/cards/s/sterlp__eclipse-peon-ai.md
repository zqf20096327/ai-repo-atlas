# sterlp/eclipse-peon-ai

⭐ 33 · Java · NOASSERTION · 推送 2026-12-05 · [GitHub](https://github.com/sterlp/eclipse-peon-ai) · [官网](https://peon-ai-4e.sterl.org/) · 个人维护

**面向 Eclipse 用户的 IDE 内 LLM 助手插件，支持本地离线推理**

以 Eclipse 插件形式集成的 LLM 助手：提供聊天界面、语音输入、文件读写与搜索、工作区上下文感知，以及编辑文件、运行 JUnit 测试、Shell 诊断、Web 抓取、代码导航等工具，并支持 Agent 模式、MCP 服务器接入、工作区记忆与自定义 Agent/Skills。基于 LangChain4j 构建，支持 Ollama、LM Studio 等本地推理，也可配置 OpenAI、Gemini、Claude 等云端 Provider。要求 Java 21 与 Eclipse 2025-12 及以上版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 插件化集成 Eclipse 工作台，感知当前工作区与选中文件
- 内置文件操作、Grep、构建、测试运行、代码导航等工具
- 支持 Ollama/LM Studio 本地推理与多家云端 Provider
- 支持 MCP 服务器、自定义 Agent、Skills 与工作区记忆

## 适用场景

- 在 Eclipse 中选中代码后询问功能或生成单元测试
- 用本地模型离线进行代码问答以保护隐私
- 让助手读取报错信息并分析原因
- 通过 MCP 服务器扩展助手的工具能力

## 场景标签

`AI 助手` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: A lightweight, context-aware LLM assistant that integrates directly into your Eclipse workbench to support developer
> L40: - **Multi-Provider** - Supports Ollama, OpenAI (and compatible), Google Gemini, Mistral AI, Anthropic Claude, and G
> L168: - LangChain4j - Java LLM framework

## 星数曲线

```mermaid
xychart-beta
    title "sterlp/eclipse-peon-ai 星数(近 3 点)"
    x-axis ["2026-11-13", "2026-11-20", "2026-12-12"]
    y-axis "stars" 31 --> 34
    line [32, 33, 33]
```

2026-11-13 32 → 2026-12-12 33（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `6ab75c548392` · [字段定义](../../DATASET.md)*
