# l33tdawg/sage

⭐ 273 · Go · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/l33tdawg/sage) · [官网](https://orcid.org/0009-0001-7248-2411) · 个人维护

**为 AI agent 提供可审计、受治理的记忆与消息层**

SAGE 是面向 AI agent 的记忆与消息基础设施：每条记忆由 agent 签名、经验证生命周期准入、按域权限限定访问，并保留可检查的审计记录。个人模式运行单个 CometBFT 验证者，多验证者部署需 BFT 法定人数；存储侧 BadgerDB 保存共识状态，SQLite/PostgreSQL+pgvector 投影记忆内容与向量。接入方式包括 MCP、Python SDK（sage-agent-sdk）与签名 REST API，CEREBRUM 本地仪表盘提供准入、权限、召回调优与联邦管理。本地默认存储，可选联邦与远程模型提供方会将数据发送到配置目的地。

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

- agent 签名写入 + 验证准入生命周期 + 审计链记忆治理
- 基于 CometBFT 的共识验证（个人单验证者 / 多验证者 BFT 法定人数）
- 三种集成途径：MCP 服务器、Python SDK、签名 REST API
- CEREBRUM 本地仪表盘含 3D 记忆图谱、权限与联邦管理

## 适用场景

- 让 Claude Code/Cursor 等客户端跨会话保留可审计的工作记忆
- 多 agent 协作时按域权限与分类控制记忆读写
- 对 agent 记忆做衰减、废弃与来源追溯治理

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: SAGE is a governed memory and messaging layer for AI agents. Every memory is
> L16: can integrate through the Python SDK or signed REST API. Recall depends on what
> L213: **Agents are not validators.** Personal mode runs one real CometBFT validator

## 星数曲线

```mermaid
xychart-beta
    title "l33tdawg/sage 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-24", "2026-12-28", "2026-12-31"]
    y-axis "stars" 266 --> 274
    line [267, 268, 269, 270, 271, 272, 273, 273]
```

2026-12-02 267 → 2026-12-31 273（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `43409dbd13c4` · [字段定义](../../DATASET.md)*
