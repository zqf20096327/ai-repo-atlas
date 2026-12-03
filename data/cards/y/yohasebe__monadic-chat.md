# yohasebe/monadic-chat

⭐ 70 · Ruby · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/yohasebe/monadic-chat) · [官网](https://yohasebe.github.io/monadic-chat/) · 个人维护

**本地托管的智能聊天机器人创建与应用开发平台**

一个本地运行的 Web 应用，用于创建和使用聊天机器人，同时是 AI 应用开发框架。核心机制是通过 Docker 给模型提供真实 Linux 环境，使 agent 可执行代码、安装包、持久化文件；支持语音交互、图像/视频处理、基于 Qdrant 与本地嵌入的 PDF 知识库（无需 API key）、基于 Presidio+spaCy 的本地匿名化，以及通过 Monadic DSL 与 Ruby/Python 扩展应用。以 macOS/Windows/Linux 安装包分发，Apache 2.0 开源。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 Docker 为 AI agent 提供可执行代码的真实 Linux 环境
- 多 provider 支持：OpenAI、Claude、Gemini、Mistral、Cohere、xAI、DeepSeek、Ollama
- 本地 PDF 知识库（Qdrant + 设备端嵌入，无需 API key）
- Monadic DSL 与 Ruby/Python 扩展自定义应用，MCP Server 集成外部工具

## 适用场景

- 本地运行聊天机器人并让 AI 执行代码和外部工具
- 构建自己的 AI 应用并接入 Docker 容器
- 离线环境下用 Ollama 进行对话
- 对发送给 AI 的文本做本地匿名化处理

## 场景标签

`聊天机器人` `Agent 框架` `图像视频处理` · 领域:Agent 开发

## 证据(README 行号)

> L17: **Monadic Chat** is a locally hosted web application for creating and utilizing intelligent chatbots. By providing 
> L63: 3. **Extensible Platform**: Not just a chatbot—a framework for building custom AI applications with Monadic DSL.

## 星数曲线

```mermaid
xychart-beta
    title "yohasebe/monadic-chat 星数(近 3 点)"
    x-axis ["2026-10-31", "2026-11-08", "2026-12-03"]
    y-axis "stars" 69 --> 72
    line [71, 70, 70]
```

2026-10-31 71 → 2026-12-03 70（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `01af8dbc87c8` · [字段定义](../../DATASET.md)*
