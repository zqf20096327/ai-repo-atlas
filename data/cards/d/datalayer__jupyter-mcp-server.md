# datalayer/jupyter-mcp-server

⭐ 1,349 · Python · BSD-3-Clause · 推送 2026-12-20 · [GitHub](https://github.com/datalayer/jupyter-mcp-server) · [官网](https://jupyter-mcp-server.datalayer.tech) · 组织维护

**让 AI agent 实时连接和管理 Jupyter Notebook 的 MCP 服务器**

由 Datalayer 开发维护的 MCP 服务器，将 Jupyter Notebook 暴露为 MCP 工具，供 Claude Desktop、Cursor 等任意 MCP 客户端实时读写 notebook、编辑单元格并执行代码，支持多模态输出与多 notebook 切换。默认通过 code-sandboxes 在 Jupyter Server 上执行，可切换 Datalayer、Kaggle、Google Colab、Modal 等沙箱后端；支持 OAuth 2.1 与作用域授权、OpenTelemetry 可观测性。可通过 uvx、Docker 或官方托管端点运行，兼容本地与 JupyterHub 部署。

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

- 将 notebook 与单元格操作、代码执行暴露为 MCP 工具，兼容任意 MCP 客户端
- 支持多种代码沙箱后端（jupyter-server、Datalayer、Kaggle、Colab、Modal 等）
- OAuth 2.1 授权与细粒度 scopes（notebooks:read/write、code:execute 等）
- 内置 hook 系统并集成 OpenTelemetry 追踪工具调用与内核执行

## 适用场景

- 让 Claude Desktop/Cursor 等 MCP 客户端直接操作本地或 JupyterHub 中的 notebook
- 在 GPU 云沙箱中由 agent 持续执行数据科学代码
- 为 AI 辅助的 notebook 编辑与调试接入实时协作能力

## 场景标签

`编码 Agent` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L7: **An MCP server developed for AI to connect and manage Jupyter Notebooks in real-time — and scale your Code Sandbox 
> L133: - 🤝 **MCP-compatible:** Works with any MCP client, such as Claude Desktop, Cursor, Windsurf, and more.
> L217: - **📦 Using `uvx` (Recommended for Quick Start):** A lightweight and fast method using `uv`. Ideal for local devel

## 星数曲线

```mermaid
xychart-beta
    title "datalayer/jupyter-mcp-server 星数(近 16 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21"]
    y-axis "stars" 1329 --> 1350
    line [1330, 1334, 1333, 1334, 1335, 1336, 1335, 1336, 1337, 1341, 1340, 1341, 1342, 1345, 1349, 1349]
```

2026-11-22 1,330 → 2026-12-21 1,349（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `e3a8885b1b6a` · [字段定义](../../DATASET.md)*
