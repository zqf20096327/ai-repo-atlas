# l33tdawg/sage

⭐ 273 · Go · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/l33tdawg/sage) · [官网](https://orcid.org/0009-0001-7248-2411) · 个人维护

**给 AI Agent 提供可治理、可审计记忆层的本地节点**

SAGE 是面向 AI Agent 的记忆与消息层：每条记忆由 Agent 签名写入，经可审查的准入生命周期后提交，按域权限与分类控制读取，并保留审计记录。个人版运行单个 CometBFT 验证者，多验证者网络需 BFT 法定人数。存储上 BadgerDB 保存共识状态，SQLite（个人）或 PostgreSQL+pgvector（集群）投影记忆与向量。通过 MCP、Python SDK 或签名 REST API 接入，附带 CEREBRUM 本地仪表盘管理准入、权限、联邦与召回。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent 签名写入 + 审查准入生命周期 + 审计轨迹的治理记忆
- 基于 CometBFT 的共识验证，个人版单验证者、多验证者需 BFT 法定人数
- MCP / Python SDK / 签名 REST API 三种接入方式
- CEREBRUM 仪表盘提供 3D 记忆视图、权限、联邦与召回调优

## 适用场景

- 让 Agent 在多次会话间记录并召回工作上下文
- 对 Agent 写入的记忆做权限与准入管控
- 多 Agent 环境下追踪记忆归属与审计

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: SAGE is a governed memory and messaging layer for AI agents. Every memory is
> L15: Works with Claude Code, Codex, Cursor and other MCP-capable clients. Developers
> L161: |MCP|Giving an existing AI client memory and coordination tools|Connection guide · MCP reference|

## 星数曲线

```mermaid
xychart-beta
    title "l33tdawg/sage 星数(近 8 点)"
    x-axis ["2026-11-30", "2026-12-04", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-24", "2026-12-28", "2026-12-29"]
    y-axis "stars" 266 --> 274
    line [267, 268, 269, 270, 271, 272, 273, 273]
```

2026-11-30 267 → 2026-12-29 273（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `cb447df4d389` · [字段定义](../../DATASET.md)*
