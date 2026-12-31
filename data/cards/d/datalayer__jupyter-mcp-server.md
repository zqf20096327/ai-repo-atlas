# datalayer/jupyter-mcp-server

⭐ 1,354 · Python · BSD-3-Clause · 推送 2026-12-30 · [GitHub](https://github.com/datalayer/jupyter-mcp-server) · [官网](https://jupyter-mcp-server.datalayer.tech) · 组织维护

**让 AI agent 实时连接与管理 Jupyter Notebook 的 MCP 服务器**

由 Datalayer 开发维护的 MCP 服务器，供 AI agent 连接并实时管理 Jupyter Notebook。提供四组工具：服务器与代码沙箱管理、Notebook 打开/切换、单元格读写编辑、代码执行（多模态输出）。v2.3.0 起基于 Loro 房间实现共享 notebook，需 Jupyter Server 侧安装 jupyter-server-nbmodel 0.3.0+；支持 OAuth 2.1 鉴权与按范围授权（读/写/执行）。可通过 uvx 或 Docker 运行，也可使用 Datalayer 托管端点；1.x 已弃用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四组 MCP 工具：沙箱/Notebook/单元格/代码执行
- 兼容任意 MCP 客户端（Claude Desktop、Cursor、Windsurf 等）
- OAuth 2.1 鉴权与 notebooks:read/write、code:execute 等范围授权
- 多沙箱后端变体：Jupyter Server、JupyterHub、Colab 等

## 适用场景

- 让 Claude Desktop/Cursor 等 MCP 客户端读写并运行我的 Notebook
- 把代码沙箱从本地扩展到云端（Datalayer、Colab 等）后端
- 团队通过 JupyterHub 部署下让 agent 操作共享 Notebook
- 通过 OpenTelemetry 跟踪 agent 的工具调用与内核执行

## 场景标签

 · 领域:LLM 基础设施/MCP 工具服务器

## 证据(README 行号)

> L7: **An MCP server developed for AI to connect and manage Jupyter Notebooks in real-time — and scale your Code Sandbox 
> L136: - 🤝 **MCP-compatible:** Works with any MCP client, such as Claude Desktop, Cursor, Windsurf, and more.
> L154: - **Server and code sandbox** — browse the Jupyter file system, list kernels, connect to

## 星数曲线

```mermaid
xychart-beta
    title "datalayer/jupyter-mcp-server 星数(近 16 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 1334 --> 1355
    line [1335, 1336, 1335, 1336, 1337, 1341, 1340, 1341, 1342, 1345, 1349, 1350, 1351, 1352, 1353, 1354]
```

2026-12-02 1,335 → 2026-12-31 1,354（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `555c2e70b841` · [字段定义](../../DATASET.md)*
