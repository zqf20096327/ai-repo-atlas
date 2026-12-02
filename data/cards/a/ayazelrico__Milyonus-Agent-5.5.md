# ayazelrico/Milyonus-Agent-5.5

⭐ 20 · Python · Apache-2.0 · 推送 2026-11-30 · [GitHub](https://github.com/ayazelrico/Milyonus-Agent-5.5) · [官网](https://www.milyonus.com/milyonus-agent) · 个人维护

**带验证记忆核心的开源自主 Agent，防记忆投毒**

一个以「验证记忆」为核心机制的开源自主 Agent：所有写入持久记忆的候选内容需经 Ingest → Quarantine → Verify → Promote 流水线，逐条记录来源溯源并存储在哈希链账本上；信任随时间衰减、需人工再确认，操作者权限（T0）依赖 Ed25519 离线签名与两阶段激活。Agent 通过 CLI、Telegram、WhatsApp、Slack、Discord 与编辑器 ACP 六种界面交互，频道默认拒绝未配对用户。内置 PoisonBench 基准。以 Python 包分发，需配置 LLM API key 或本地运行时。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 记忆写入流水线：Ingest → Quarantine → Verify → Promote，逐条溯源
- 信任衰减机制与人工再确认（agent 无再确认工具）
- T0 操作者权限：Ed25519 签名 + 两阶段激活，密钥存于主机之外
- 六种交互界面：CLI/Telegram/WhatsApp/Slack/Discord/ACP 编辑器

## 适用场景

- 需要长期记忆且担心记忆被投毒的自主 Agent 部署
- 通过 Telegram/Slack 等聊天渠道运行带配对认证的私人 Agent
- 对记忆来源做审计与按来源级联撤销

## 场景标签

`Agent 记忆` `聊天机器人` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L5: An open-source, self-improving autonomous agent with a **verified-memory core** —
> L26: |Memory write|Agent writes directly|**Ingest → Quarantine → Verify → Promote**|
> L57: Multi-provider: **Anthropic** (default, most poisoning-resistant), **OpenAI**,

## 星数曲线

```mermaid
xychart-beta
    title "ayazelrico/Milyonus-Agent-5.5 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-02"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-29 20 → 2026-12-02 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `6b1761eeded8` · [字段定义](../../DATASET.md)*
