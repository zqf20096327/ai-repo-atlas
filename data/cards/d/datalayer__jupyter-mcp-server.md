# datalayer/jupyter-mcp-server

⭐ 1,352 · Python · BSD-3-Clause · 推送 2026-12-27 · [GitHub](https://github.com/datalayer/jupyter-mcp-server) · [官网](https://jupyter-mcp-server.datalayer.tech) · 组织维护

**让 AI agent 实时连接和管理 Jupyter Notebook 的 MCP 服务器**

由 Datalayer 开发的 MCP 服务器，使 MCP 客户端（如 Claude Desktop、Cursor 等）能够实时操作 Jupyter Notebook：提供文件系统浏览、内核管理、笔记本打开/编辑/切换、单元格读写与代码执行等工具，输出支持图片、图表等多模态内容。支持本地 Jupyter、JupyterHub 及 Datalayer 托管部署，代码沙箱可切换到 Kaggle、Colab、Modal、E2B 等后端。通过 uvx 或 Docker 运行，1.x 版本已弃用，需升级到 2.x；自 2.3.0 起默认使用 Loro 协作后端。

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

- 提供笔记本、单元格、执行、沙箱四组 MCP 工具，支持多模态输出
- 兼容任意 MCP 客户端（Claude Desktop、Cursor、Windsurf 等）
- 代码沙箱支持 jupyter-server、datalayer、kaggle、colab、modal 等多种后端
- 内置 OpenTelemetry 钩子系统追踪工具调用与内核执行

## 适用场景

- 让 AI 编程助手直接读写并运行我的 Jupyter Notebook 单元格
- 在 JupyterLab 中通过 agent 自动执行和调试代码
- 把 notebook 代码执行扩展到云端沙箱后端运行

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: **An MCP server developed for AI to connect and manage Jupyter Notebooks in real-time — and scale your Code Sandbox 
> L145: - 🤝 **MCP-compatible:** Works with any MCP client, such as Claude Desktop, Cursor, Windsurf, and more.
> L163: - **Server and code sandbox** — browse the Jupyter file system, list kernels, connect to

## 星数曲线

```mermaid
xychart-beta
    title "datalayer/jupyter-mcp-server 星数(近 16 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-24", "2026-12-25", "2026-12-27"]
    y-axis "stars" 1332 --> 1352
    line [1333, 1334, 1335, 1336, 1335, 1336, 1337, 1341, 1340, 1341, 1342, 1345, 1349, 1350, 1351, 1351]
```

2026-11-28 1,333 → 2026-12-27 1,351（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `e8ab8947779a` · [字段定义](../../DATASET.md)*
