# ayazelrico/Milyonus-Agent-5.5

⭐ 20 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/ayazelrico/Milyonus-Agent-5.5) · [官网](https://www.milyonus.com/milyonus-agent) · 个人维护

**带验证记忆核心的自我改进自治 agent，供个人用户持续对话使用**

基于 Python 的开源自治 agent，核心机制是验证记忆管线：所有记忆候选先进入隔离区，经校验后按 T0-T4 信任层级晋升，每条记忆带来源戳并记录在哈希链账本上，支持按来源级联撤销、负记忆与改写检测、信任衰减与限速再确认。同一 agent 核心通过 CLI、Telegram、WhatsApp、Slack、Discord 与编辑器 ACP 六种界面访问，各通道默认拒绝、需一次性配对码。Memory 写入采用 Ingest→Quarantine→Verify→Promote 流程而非直接写入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 记忆写入走 Ingest→Quarantine→Verify→Promote 管线，带来源戳与哈希链账本
- 按来源级联撤销（memory revoke --source）与信任衰减机制
- Ed25519 签名的操作者权限（T0）两阶段确认
- 六种访问界面：CLI/TUI、Telegram、WhatsApp、Slack、Discord、编辑器 ACP

## 适用场景

- 需要一个跨会话保留记忆且可审计记忆来源的个人 AI 助手
- 通过 Telegram/Slack 等聊天工具随时与 agent 对话
- 对记忆投毒风险有防护需求的自治 agent 场景

## 场景标签

`Agent 记忆` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L5: An open-source, self-improving autonomous agent with a **verified-memory core** —
> L201: Milyonus has **no direct-write path** to durable memory. Every candidate flows
> L64: The same agent core runs behind **six surfaces**, all default-deny with in-chat approval:

## 星数曲线

```mermaid
xychart-beta
    title "ayazelrico/Milyonus-Agent-5.5 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-21"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-29 20 → 2026-12-21 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `690f324b4430` · [字段定义](../../DATASET.md)*
