# ohdearquant/lionagi

⭐ 412 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/ohdearquant/lionagi) · [官网](https://khive.ai) · 组织维护

**面向与语言模型协作程序的 Python 编排库**

lionagi 提供 Branch 与 Session 两层结构：Branch 保存一段会话、向模型发问并执行模型请求的函数调用；Session 持有多个 Branch 并运行操作图。核心机制包括：以 pydantic 模型约束回答格式并对错误格式自动重问、函数/MCP/文件/Web 工具接入、按轮次/时间/成本的运行限制、可并行的 flow 图、以及保存在内存或 SQLite 的完整调用记录。支持 OpenAI 等多家服务商及自定义函数作为模型来源。2.0 版本开发中，当前默认安装 1.x。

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

- pydantic 模型约束回答格式，错误格式自动重问
- 支持任意标注函数、MCP 服务器、文件与 Web 工具
- branch.run 支持按轮次、时间或成本设定运行上限
- 操作图 flow 支持无依赖操作并行执行，调用记录可存 SQLite

## 适用场景

- 构建需要函数调用与结构化输出的 LLM 程序
- 编排多分支会话并按操作图并行执行
- 需要留存完整模型调用记录用于回溯的场景

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L8: lionagi is a Python library for programs that work with language models. A `Branch` is one conversation: it keeps
> L48: - **Objects as answers.** Give a pydantic model and get one back. An answer in the wrong form is asked for again.
> L55: - **Many models.** OpenAI, Anthropic, Gemini, OpenRouter, DeepSeek, Groq, NVIDIA NIM, Perplexity, Ollama, any serve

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `70bf3c36f89e` · [字段定义](../../DATASET.md)*
