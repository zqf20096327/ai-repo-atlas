# guinacio/streamlit-mcp-playground

⭐ 50 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/guinacio/streamlit-mcp-playground) · 个人维护

**本地试运行 MCP 服务器的桌面应用：跑工具、看模型调用全程**

以 Streamlit + FastMCP + LangChain 编写的本地 Web 应用，用于试用 MCP 服务器：手动执行工具、读取资源与提示词，或让模型调用工具并逐步展示调用参数、耗时与返回结果。默认在每次非只读工具调用前向用户请求确认，支持 stdio 与 Streamable HTTP 两种连接方式、服务器列表的 JSON 导入导出，以及带 SHA-256 校验的 Skills 扩展（SEP-2640）。不带历史记录，不使用数据库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 逐步展示模型的工具调用：参数、耗时与返回内容
- 非只读工具调用默认先请求用户确认
- 支持 stdio 与 Streamable HTTP 连接及 bearer/OAuth 等认证
- Skills 支持：SHA-256 校验、按会话授权、skill 内不执行脚本

## 适用场景

- 开发 MCP 服务器时逐步调试工具调用与返回结果
- 试用一个新 MCP 服务器提供的资源、提示词与技能
- 在本地沙盒外安全地观察模型如何使用工具

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: An app to try out servers that use the Model Context Protocol (MCP). It runs on your computer and is written in Pyth
> L5: - Connect to a server: a command on your computer (stdio) or an address (Streamable HTTP).
> L7: - Let a model use the tools, and see each step: what was called, with which arguments, how long it took and what cam

## 星数曲线

```mermaid
xychart-beta
    title "guinacio/streamlit-mcp-playground 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-27"]
    y-axis "stars" 49 --> 51
    line [50, 50]
```

2026-12-26 50 → 2026-12-27 50（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `a80447e1f01b` · [字段定义](../../DATASET.md)*
