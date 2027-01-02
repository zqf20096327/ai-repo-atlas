# datalayer/jupyter-mcp-server

⭐ 1,352 · Python · BSD-3-Clause · 推送 2027-01-01 · [GitHub](https://github.com/datalayer/jupyter-mcp-server) · [官网](https://jupyter-mcp-server.datalayer.tech) · 组织维护

**让 AI agent 实时连接和管理 Jupyter Notebook 的 MCP 服务器**

Datalayer 开发的 MCP 服务器，向任意 MCP 客户端暴露 Jupyter 工具：浏览文件系统、开关多笔记本、读写单元格、运行代码（多模态输出）、响应式单元格与 JupyterLab 命令集成。支持本地、JupyterHub、Datalayer 托管及多种云端沙箱后端，v2.3.0 起用 Loro 处理协作房间，提供 OAuth 2.1 鉴权与 OpenTelemetry 观测。BSD 3-Clause 开源，PyPI 安装，也可用官方托管端点；1.x 已弃用。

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

- MCP 工具分五组：服务器/沙箱、笔记本、单元格、执行、响应式单元格
- 兼容任意 Jupyter 部署与 Datalayer/Kaggle/Colab 等云端沙箱后端
- OAuth 2.1 鉴权，按 scope 控制每个 agent 可执行的操作
- OpenTelemetry 钩子追踪工具调用与内核执行

## 适用场景

- 让 Claude Desktop / Cursor 等客户端实时读写并运行 Jupyter 笔记本
- 把代码沙箱从本地扩展到云端 GPU 后端
- 团队通过 JupyterHub 安全地授权 agent 访问笔记本

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: # 🪐🔧 Jupyter MCP Server
> L84: **Jupyter MCP Server 2 runs on the MCP Python SDK 2**
> L136: - 🤝 **MCP-compatible:** Works with any MCP client, such as Claude Desktop, Cursor, Windsurf, and more.

## 星数曲线

```mermaid
xychart-beta
    title "datalayer/jupyter-mcp-server 星数(近 16 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1334 --> 1355
    line [1335, 1336, 1337, 1341, 1340, 1341, 1342, 1345, 1349, 1350, 1351, 1352, 1353, 1354, 1353, 1353]
```

2026-12-04 1,335 → 2027-01-02 1,353（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `2ed14e3b2c2f` · [字段定义](../../DATASET.md)*
