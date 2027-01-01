# datalayer/jupyter-mcp-server

⭐ 1,353 · Python · BSD-3-Clause · 推送 2026-12-31 · [GitHub](https://github.com/datalayer/jupyter-mcp-server) · [官网](https://jupyter-mcp-server.datalayer.tech) · 组织维护

**让 AI agent 实时连接和操作 Jupyter Notebook 的 MCP 服务器**

Datalayer 开发的 MCP 服务器，让 AI agent 通过 MCP 协议实时读取、编辑和执行 Jupyter Notebook。工具分五组：服务器与代码沙箱、Notebook 管理、单元格编辑、代码执行（多模态输出）、响应式单元格。兼容任意 MCP 客户端，支持本地 Jupyter、JupyterHub 及多种云端沙箱后端。自 2.3.0 起默认使用 Loro 管理协作房间；提供 OAuth 2.1 认证与基于 scope 的权限控制；内置 OpenTelemetry 钩子用于追踪工具调用。1.x 版本已弃用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五组 MCP 工具：沙箱管理、Notebook/单元格操作、代码执行、响应式单元格
- 兼容任意 MCP 客户端（Claude Desktop、Cursor、Windsurf 等）
- OAuth 2.1 认证，scope 级权限控制（notebooks:read/write、code:execute 等）
- 支持多种沙箱后端：本地、Datalayer、Kaggle、Colab、Modal、E2B 等

## 适用场景

- 让 Claude Desktop/Cursor 等 agent 直接读写和运行我的 Notebook
- 在云端 GPU 沙箱中执行 agent 生成的分析代码
- 团队通过 JupyterHub 让 agent 安全访问共享 Notebook

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L7: **An MCP server developed for AI to connect and manage Jupyter Notebooks in real-time — and scale your Code Sandbox 
> L136: - 🤝 **MCP-compatible:** Works with any MCP client, such as Claude Desktop, Cursor, Windsurf, and more.
> L154: - **Server and code sandbox** — browse the Jupyter file system, list kernels, connect to

## 星数曲线

```mermaid
xychart-beta
    title "datalayer/jupyter-mcp-server 星数(近 16 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 1334 --> 1355
    line [1336, 1335, 1336, 1337, 1341, 1340, 1341, 1342, 1345, 1349, 1350, 1351, 1352, 1353, 1354, 1353]
```

2026-12-03 1,336 → 2027-01-01 1,353（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `f9bb13e0e32e` · [字段定义](../../DATASET.md)*
