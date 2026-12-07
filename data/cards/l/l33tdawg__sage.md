# l33tdawg/sage

⭐ 268 · Go · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/l33tdawg/sage) · [官网](https://orcid.org/0009-0001-7248-2411) · 个人维护

**为 AI agent 提供可审计、权限受控的记忆与消息层**

SAGE 是面向 AI agent 的治理化记忆与消息层：每条记忆由 agent 签名写入，经验证生命周期准入后进入召回，按域权限与分类控制访问，并保留审计轨迹。本地节点默认运行单个 CometBFT 验证者，多验证者网络需 BFT 仲裁；存储用 BadgerDB 保存共识状态，SQLite 或 PostgreSQL+pgvector 投影记忆与向量。通过 MCP、Python SDK 或签名 REST API 接入，CEREBRUM 本地面板提供链健康、召回调优、联邦与任务管理。可选联邦、连接器与远程模型提供方会将数据发送到所配置目的地。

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

- agent 签名写入 + 验证准入生命周期 + 审计轨迹的记忆治理
- CometBFT 单验证者/多验证者 BFT 仲裁的共识提交
- MCP、Python SDK、签名 REST API 三种接入方式
- CEREBRUM 本地面板：3D 记忆脑图、链健康、任务收件箱与联邦管理

## 适用场景

- 让 Claude Code/Cursor 等 agent 跨会话保留并召回工作上下文
- 团队需要对 agent 写入的记忆做审核与权限管控
- 多 agent 之间的任务分配与收件箱协作

## 场景标签

`Agent 记忆` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: SAGE is a governed memory and messaging layer for AI agents. Every memory is
> L15: Works with Claude Code, Codex, Cursor and other MCP-capable clients. Developers
> L162: |Python SDK|Building a memory-aware agent or application with sync/async clients|Developer quickstart · SDK refere

## 星数曲线

```mermaid
xychart-beta
    title "l33tdawg/sage 星数(近 6 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-26", "2026-11-29", "2026-12-04", "2026-12-07"]
    y-axis "stars" 256 --> 269
    line [257, 265, 266, 267, 268, 268]
```

2026-11-07 257 → 2026-12-07 268（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `bbe5c6bc1262` · [字段定义](../../DATASET.md)*
