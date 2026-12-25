# jeromeboivin/ollama-chat

⭐ 23 · Python · 推送 2026-11-20 · [GitHub](https://github.com/jeromeboivin/ollama-chat) · 个人维护

**本地 LLM 的可扩展 Python CLI 聊天工具，支持 RAG 与插件**

基于 Python 的命令行聊天工具，通过 Ollama 与 Llama-Cpp 服务器接入本地大模型，也可切换至 OpenAI API。内置基于 ChromaDB 的 RAG：支持命令行文档索引与查询、可配置分块策略、选择性索引、自动摘要增强检索，以及网页搜索后将内容入库。提供插件系统（监听用户输入、注入自定义命令与系统提示词人格）、跨会话对话记忆，会话可自动保存。安装需 git clone 源码并使用 Python 3.11 虚拟环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 Ollama / Llama-Cpp 服务器运行本地模型，数据不出本机
- ChromaDB 集成的 RAG：命令行索引/查询、高级分块、自动摘要
- 插件系统：自定义命令、行为与聊天机器人人格
- /web 网页搜索命令：抓取文章、分块并入库 ChromaDB

## 适用场景

- 在终端与本地 LLM 对话而不把数据发到外部
- 把本地文档夹索引进向量库后做检索问答
- 通过写插件扩展聊天命令与机器人人格

## 场景标签

`聊天机器人` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L1: # Ollama-Chat: Extensible CLI for Local Language Models and OpenAI Models
> L3: **Ollama-Chat** is a powerful, customizable Python CLI tool that interacts with local Language Models (LLMs) via `Ol
> L8: - **Local and Private LLM Integration:** Interact with local LLMs through `Ollama` and `Llama-Cpp` for high-performa

## 星数曲线

```mermaid
xychart-beta
    title "jeromeboivin/ollama-chat 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-11-26 23 → 2026-12-25 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `50ae66a0e434` · [字段定义](../../DATASET.md)*
