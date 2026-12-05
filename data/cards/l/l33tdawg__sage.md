# l33tdawg/sage

⭐ 268 · Go · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/l33tdawg/sage) · [官网](https://orcid.org/0009-0001-7248-2411) · 个人维护

**给 AI agent 提供可审计签名记忆层的基础设施**

SAGE 是面向 AI agent 的受治理记忆与消息层：每条记忆由 agent 签名、经可审查的准入流程提交、按域权限与密级控制访问，并保留审计历史。通过 MCP、Python SDK（sync/async 客户端）或签名 REST API 接入；个人节点跑单个 CometBFT 验证者，多验证者部署需 BFT 法定人数。存储用 BadgerDB（共识状态）与 SQLite/PostgreSQL+pgvector（记忆与向量）。附 CEREBRUM 本地仪表盘，含任务、收件箱、联邦与加密 vault。注意准入校验不保证记忆内容为真。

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

- 每条记忆 agent 签名署名，经验证者共识准入后进入召回
- MCP / Python SDK / 签名 REST 三种集成路径
- CEREBRUM 仪表盘：3D 记忆脑图、链健康、准入与权限管理
- 跨链联邦与 Read/Copy 边界策略、vault 静态加密

## 适用场景

- 让 Claude Code/Cursor 等客户端在会话间保留经验记忆
- 多 agent 协作时按域权限和密级控制记忆读写
- 需要审计 agent 写入内容来源的合规场景

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: SAGE is a governed memory and messaging layer for AI agents. Every memory is
> L15: Works with Claude Code, Codex, Cursor and other MCP-capable clients. Developers
> L162: |Python SDK|Building a memory-aware agent or application with sync/async clients|Developer quickstart · SDK refere

## 星数曲线

```mermaid
xychart-beta
    title "l33tdawg/sage 星数(近 7 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-26", "2026-11-29", "2026-12-04", "2026-12-05"]
    y-axis "stars" 256 --> 269
    line [259, 257, 265, 266, 267, 268, 268]
```

2026-11-02 259 → 2026-12-05 268（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `3c0676862c0e` · [字段定义](../../DATASET.md)*
