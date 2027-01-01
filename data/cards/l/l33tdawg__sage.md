# l33tdawg/sage

⭐ 273 · Go · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/l33tdawg/sage) · [官网](https://orcid.org/0009-0001-7248-2411) · 个人维护

**AI agent 的受治理记忆与消息层：签名、准入、审计**

面向 AI agent 的本地记忆与消息基础设施：每条记忆由 agent 签名写入，经可审查的验证生命周期准入，按域权限与分类控制访问，保留可检视的审计轨迹；提供语义召回、置信度与衰减/弃用等生命周期控制，以及任务分配、统一收件箱与运行时接管等协作机制。个人模式运行单个 CometBFT 验证者，多验证者需 BFT 法定人数。本地节点配套 CEREBRUM 仪表盘，通过 MCP、Python SDK 或签名 REST API 接入。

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

- agent 签名写入 + 验证准入 + 审计轨迹的记忆治理流程
- MCP、Python SDK（sage-agent-sdk）、签名 REST API 三种接入方式
- 个人单验证者与多验证者 BFT 法定人数两种部署拓扑
- 可选 AES-256-GCM vault 静态加密与受控联邦

## 适用场景

- 让 agent 跨会话保留设计决策与踩坑记录并按权限召回
- 多个 agent 之间做任务分配、认领与回复的协作协调
- 需要记忆写入可签名溯源、可人工审查的合规场景

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: SAGE is a governed memory and messaging layer for AI agents. Every memory is
> L15: Works with Claude Code, Codex, Cursor and other MCP-capable clients. Developers
> L166: |MCP|Giving an existing AI client memory and coordination tools|Connection guide · MCP reference|

## 星数曲线

```mermaid
xychart-beta
    title "l33tdawg/sage 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-24", "2026-12-28", "2027-01-01"]
    y-axis "stars" 266 --> 274
    line [267, 268, 269, 270, 271, 272, 273, 273]
```

2026-12-03 267 → 2027-01-01 273（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `b458852cee30` · [字段定义](../../DATASET.md)*
