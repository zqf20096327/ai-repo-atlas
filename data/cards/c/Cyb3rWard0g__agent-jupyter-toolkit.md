# Cyb3rWard0g/agent-jupyter-toolkit

⭐ 27 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/Cyb3rWard0g/agent-jupyter-toolkit) · 个人维护

**为 AI agent 提供经 Jupyter kernel 执行代码的工具库与 MCP server**

Python 库 + MCP server 的双层项目：核心库提供异步 kernel 会话（本地/远程/附加 notebook）、代码执行、notebook 文档传输、单元编辑、变量管理与依赖跟踪，供任意 agent 框架直接集成；同时按 Model Context Protocol 提供 mcp-jupyter-notebook server，将同一能力以标准化工具暴露，并附可选 PostgreSQL 数据工具与 Azure Monitor Logs 工具。pip 安装，Apache 2.0 许可。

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

- 异步 kernel 会话支持本地/远程/附加 notebook 三种模式
- MCP server 支持 stdio 传输（VS Code、Cursor、Claude Desktop）
- 可选 PostgreSQL 工具：schema 探索与 query→DataFrame
- 可选 Azure Monitor Logs 工具，KQL 查询以可见单元格保留结果

## 适用场景

- 让 agent 框架通过 Jupyter kernel 执行代码并维护持久会话
- 为支持 MCP 的客户端接入 Jupyter 能力
- 在 notebook 中连接 PostgreSQL 做数据工作流
- 通过 notebook 查询 Azure Monitor Logs/Sentinel 日志

## 场景标签

`Agent 框架` `数据分析` · 领域:Agent 开发

## 证据(README 行号)

> L11: project offers a Python library with async kernel sessions, notebook document
> L13: framework can integrate directly. To align with the community's adoption of
> L14: Model Context Protocol (MCP), the project also ships an MCP server that exposes

## 星数曲线

```mermaid
xychart-beta
    title "Cyb3rWard0g/agent-jupyter-toolkit 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-07", "2026-12-17", "2026-12-23", "2026-12-26"]
    y-axis "stars" 24 --> 28
    line [26, 25, 26, 27, 27]
```

2026-11-27 26 → 2026-12-26 27（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `6f10ada893de` · [字段定义](../../DATASET.md)*
