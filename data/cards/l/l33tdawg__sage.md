# l33tdawg/sage

⭐ 270 · Go · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/l33tdawg/sage) · [官网](https://orcid.org/0009-0001-7248-2411) · 个人维护

**为 AI Agent 提供带签名、准入与审计的治理型记忆层**

SAGE 是面向 AI Agent 的治理型记忆与消息层：每条记忆由 Agent 签名、经审查性准入流程提交、按权限范围限定访问，并保留可检查的审计轨迹。本地运行单个 CometBFT 验证者，多验证者网络需 BFT 法定人数。支持 MCP 客户端（Claude Code、Codex、Cursor）、Python SDK 与签名 REST API 三种接入方式，提供 CEREBRUM 本地仪表盘管理链健康、联邦、召回调优与任务；存储层为 BadgerDB 加 SQLite/PostgreSQL+pgvector。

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

- Agent 签名写入 + 审查准入生命周期 + 审计轨迹的记忆治理
- 支持 MCP、Python SDK 与签名 REST API 三种接入方式
- 个人节点单验证者，多验证者部署走 BFT 共识，可联邦多链
- CEREBRUM 本地仪表盘：3D 记忆脑图、召回引擎调优、vault 加密

## 适用场景

- 让 AI 客户端跨会话记录并召回有出处的工作经验
- 团队对 Agent 记忆的准入、权限与分类做管控
- 多验证者部署下跨链联邦共享 Agent 记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: SAGE is a governed memory and messaging layer for AI agents. Every memory is
> L15: Works with Claude Code, Codex, Cursor and other MCP-capable clients. Developers
> L206: **Agents are not validators.** Personal mode runs one real CometBFT validator

## 星数曲线

```mermaid
xychart-beta
    title "l33tdawg/sage 星数(近 6 点)"
    x-axis ["2026-11-17", "2026-11-26", "2026-11-29", "2026-12-04", "2026-12-12", "2026-12-16"]
    y-axis "stars" 264 --> 271
    line [265, 266, 267, 268, 269, 270]
```

2026-11-17 265 → 2026-12-16 270（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `3fbaeb031c96` · [字段定义](../../DATASET.md)*
