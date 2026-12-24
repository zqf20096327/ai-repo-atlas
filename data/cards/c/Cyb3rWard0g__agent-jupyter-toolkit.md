# Cyb3rWard0g/agent-jupyter-toolkit

⭐ 27 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/Cyb3rWard0g/agent-jupyter-toolkit) · 个人维护

**为 AI Agent 提供经 Jupyter 内核执行代码的工具库与 MCP 服务器**

提供 Python 库与 MCP 服务器两个包：库层面支持异步内核会话（本地/远程/附加）、代码执行、notebook 文档传输、单元格编辑、包管理、依赖追踪与变量检查；MCP 服务器将上述能力以标准化工具暴露给 AI Agent，可选附 PostgreSQL 查询工具与 Azure Monitor Logs 工具。通过 pip 安装，开发采用 uv monorepo 布局，Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 异步 Jupyter 内核会话，支持本地、远程与附加 notebook 模式
- MCP 服务器将工具套件标准化暴露（stdio 传输适配 VS Code/Cursor/Claude Desktop）
- 可选 PostgreSQL 工具（schema 探索、查询转 DataFrame）与 Azure Monitor Logs 工具
- 支持变量管理、依赖追踪与 MIME 序列化

## 适用场景

- 让 Agent 在 Jupyter 内核中执行代码并获得持久化、可复现的工作流
- 将 Jupyter 能力通过 MCP 接入 VS Code/Cursor/Claude Desktop
- 在 notebook 内做 PostgreSQL 数据查询与 Azure 日志分析

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L8: An open-source project to provide the right tools for AI agents to execute
> L14: Model Context Protocol (MCP), the project also ships an MCP server that exposes
> L22: |**agent-jupyter-toolkit**|PyPI version Downloads|Async kernel sessions (local/remote/attach), code execution, note

## 星数曲线

```mermaid
xychart-beta
    title "Cyb3rWard0g/agent-jupyter-toolkit 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-12-07", "2026-12-17", "2026-12-23", "2026-12-24"]
    y-axis "stars" 24 --> 28
    line [26, 25, 26, 27, 27]
```

2026-11-25 26 → 2026-12-24 27（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8820188ef171` · [字段定义](../../DATASET.md)*
