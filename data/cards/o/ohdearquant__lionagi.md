# ohdearquant/lionagi

⭐ 412 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/ohdearquant/lionagi) · [官网](https://khive.ai) · 组织维护

**Python LLM 编排库：管理会话、调用模型与工具**

lionagi 是一个与语言模型协作的 Python 库。核心抽象为 Branch（单次对话：保存消息、请求模型、按模型请求调用函数）与 Session（管理多个 Branch 并在其上运行操作图）。提供 pydantic 对象形式的结构化回答、函数与 MCP 工具调用、按轮次/时间/成本限制的运行、并行无依赖操作的流程编排，以及内存或 SQLite 的调用记录。当前默认发布 1.x 版本，2.0 版本处于开发中、尚无正式发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Branch/Session 双层抽象，支持在多会话上运行操作图
- pydantic 对象作为回答格式，格式不符时自动重试请求
- 支持函数、MCP 服务器工具及文件/网页工具的按名启用
- 调用记录可存内存或 SQLite，运行受轮次/时间/成本限制

## 适用场景

- 构建需要多轮对话与函数调用的 LLM 程序
- 以操作图方式并行编排多个模型调用流程
- 接入多家模型服务商并统一记录每次调用

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L8: lionagi is a Python library for programs that work with language models. A `Branch` is one conversation: it keeps
> L10: Branches and runs a graph of operations over them.
> L56: - **Many models.** OpenAI, Anthropic, Gemini, OpenRouter, DeepSeek, Groq, NVIDIA NIM, Perplexity, Ollama, any serve

## 星数曲线

```mermaid
xychart-beta
    title "ohdearquant/lionagi 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-18", "2027-01-02"]
    y-axis "stars" 411 --> 414
    line [413, 412, 412]
```

2026-12-04 413 → 2027-01-02 412（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `318cab8ea89c` · [字段定义](../../DATASET.md)*
