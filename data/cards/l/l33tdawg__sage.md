# l33tdawg/sage

⭐ 271 · Go · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/l33tdawg/sage) · [官网](https://orcid.org/0009-0001-7248-2411) · 个人维护

**给 AI 代理提供带治理与审计的持久记忆层**

SAGE 是面向 AI 代理的受治理记忆与消息层：每条记忆由代理签名写入、经可审查的准入流程（个人节点单验证者投票，多验证者需 BFT 法定人数）、按权限与分级限定访问，并保留可审计历史。通过 MCP 供 Claude Code/Codex/Cursor 等客户端接入，另提供 Python SDK 与签名 REST API；本地运行节点，CEREBRUM 仪表盘可检视记忆、共识健康与任务收件箱。存储用 BadgerDB（共识态）与 SQLite/PostgreSQL+pgvector（记忆向量）。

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

- 代理签名写入 + 准入生命周期 + 审计留痕的记忆管理
- MCP / Python SDK / 签名 REST 三种集成方式
- 基于 CometBFT 的验证者共识与可选联邦部署
- CEREBRUM 本地仪表盘：3D 记忆脑图、任务收件箱、召回调优

## 适用场景

- 让代理跨会话记住设计决策与失败教训并按权限取用
- 团队对代理写入的记忆做准入审查与分级管控
- 多验证者部署下审计代理记忆的提交链路

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: SAGE is a governed memory and messaging layer for AI agents. Every memory is
> L161: |MCP|Giving an existing AI client memory and coordination tools|Connection guide · MCP reference|
> L206: **Agents are not validators.** Personal mode runs one real CometBFT validator

## 星数曲线

```mermaid
xychart-beta
    title "l33tdawg/sage 星数(近 8 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-29", "2026-12-04", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-23"]
    y-axis "stars" 264 --> 272
    line [265, 266, 267, 268, 269, 270, 271, 271]
```

2026-11-24 265 → 2026-12-23 271（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `dd2a69b6b4a8` · [字段定义](../../DATASET.md)*
