# l33tdawg/sage

⭐ 271 · Go · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/l33tdawg/sage) · [官网](https://orcid.org/0009-0001-7248-2411) · 个人维护

**给 AI agent 提供可治理、可审计的记忆与消息层**

SAGE 是面向 AI agent 的受治理记忆与消息层：每条记忆由 agent 签名写入、经可审查的准入生命周期提交，按权限与分级控制访问，并保留可检视的审计轨迹。支持个人单验证器节点与多验证器 BFT 法定人数网络，本地默认存储，可选联邦、连接器与加密保管库。通过 MCP（HTTP/stdio）、Python SDK 或签名 REST API 接入，配套 CEREBRUM 本地仪表盘管理准入、召回与任务协作。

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

- agent 签名写入 + 审查准入生命周期 + 审计轨迹
- 支持 CometBFT 共识（个人单验证器 / 多验证器 BFT 网络）
- MCP、Python SDK、签名 REST API 三种接入方式
- CEREBRUM 本地仪表盘：链健康、联邦、召回调优、任务与加密控制

## 适用场景

- 让跨会话工作的 agent 记录并召回经验与决策
- 团队对 agent 记忆的写入、访问与准入做治理审计
- 多 agent 间的任务分配、收件箱与运行时交接

## 场景标签

`Agent 记忆` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: SAGE is a governed memory and messaging layer for AI agents. Every memory is
> L15: Works with Claude Code, Codex, Cursor and other MCP-capable clients. Developers
> L162: |Python SDK|Building a memory-aware agent or application with sync/async clients|Developer quickstart · SDK refere

## 星数曲线

```mermaid
xychart-beta
    title "l33tdawg/sage 星数(近 7 点)"
    x-axis ["2026-11-18", "2026-11-26", "2026-11-29", "2026-12-04", "2026-12-12", "2026-12-16", "2026-12-17"]
    y-axis "stars" 264 --> 271
    line [265, 266, 267, 268, 269, 270, 270]
```

2026-11-18 265 → 2026-12-17 270（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `756f21166fcd` · [字段定义](../../DATASET.md)*
