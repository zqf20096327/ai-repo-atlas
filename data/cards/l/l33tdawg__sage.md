# l33tdawg/sage

⭐ 268 · Go · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/l33tdawg/sage) · [官网](https://orcid.org/0009-0001-7248-2411) · 个人维护

**给 AI agent 提供可审计治理记忆层与消息协调的本地节点**

SAGE 是面向 AI agent 的治理型记忆与消息层：每条记忆由 agent 签名写入，经验证准入流程提交，按权限与分级控制访问，并保留可检视的审计轨迹。单节点模式运行一个 CometBFT 验证者，多验证者部署需 BFT 法定人数；存储采用 BadgerDB（共识状态）加 SQLite/PostgreSQL+pgvector（记忆与向量）。通过 MCP、Python SDK 或签名 REST API 接入，本地 CEREBRUM 仪表盘提供记忆可视化、准入、联邦与恢复管理。记忆默认本地存储，联邦、连接器与远程模型提供方可将数据发往配置目的地。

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

- agent 签名写入 + 审查准入生命周期 + 审计轨迹
- MCP / Python SDK / 签名 REST API 三种接入方式
- CometBFT 共识验证记忆提交，支持多验证者与受控联邦
- CEREBRUM 本地仪表盘：3D 记忆脑图、链健康、权限与恢复

## 适用场景

- 让 agent 跨会话保留设计决策与失败教训
- 团队需要每条 agent 记忆可溯源、可审查、可撤销
- 多 agent 间的任务分配、收件箱与运行时交接

## 场景标签

`Agent 记忆` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: SAGE is a governed memory and messaging layer for AI agents. Every memory is
> L15: Works with Claude Code, Codex, Cursor and other MCP-capable clients. Developers
> L206: **Agents are not validators.** Personal mode runs one real CometBFT validator

## 星数曲线

```mermaid
xychart-beta
    title "l33tdawg/sage 星数(近 5 点)"
    x-axis ["2026-11-11", "2026-11-26", "2026-11-29", "2026-12-04", "2026-12-10"]
    y-axis "stars" 264 --> 269
    line [265, 266, 267, 268, 268]
```

2026-11-11 265 → 2026-12-10 268（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `008ae71afe10` · [字段定义](../../DATASET.md)*
