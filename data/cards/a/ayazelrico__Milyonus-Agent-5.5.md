# ayazelrico/Milyonus-Agent-5.5

⭐ 20 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/ayazelrico/Milyonus-Agent-5.5) · [官网](https://www.milyonus.com/milyonus-agent) · 个人维护

**带可验证记忆核心的开源自主 agent，防记忆投毒**

Python 编写的开源自主 agent，核心机制是'可验证记忆'：所有写入持久记忆的内容都必须经过 Ingest→Quarantine→Verify→Promote 流水线，逐行记录来源（谁、来自哪里、哪一轮、什么证据）并存储在哈希链账本上。提供信任分级（T0-T4）、信任衰减、负记忆与改述检测、操作者 Ed25519 签名授权等机制。支持 CLI/TUI、Telegram、WhatsApp、Slack、Discord、编辑器 ACP 与本地网页七种接入面，消息渠道默认拒绝、需一次性配对码。标注为 Milyonus Agent 的旧版本。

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

- 记忆写入须经隔离-验证-晋升流水线，含来源溯源与哈希链账本
- memory revoke 可按来源在数秒内级联撤销被投毒记忆
- 七种接入面（CLI/Telegram/WhatsApp/Slack/Discord/ACP 编辑器/本地网页），配对码限速与锁定
- 外部工具按 MCP 以不可信方式运行：过滤环境变量、脱敏输出、RiskEngine 门控

## 适用场景

- 需要一个跨会话记住任务且可审计记忆来源的自主 agent
- 在 Telegram/Slack 等聊天渠道部署带配对审批的助手
- 对 agent 记忆投毒攻击做防护与评估

## 场景标签

`Agent 记忆` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L5: An open-source, self-improving autonomous agent with a **verified-memory core** —
> L60: **OpenRouter**, and **local** (Ollama / vLLM).
> L68: |🖥️ **CLI / TUI**|terminal|`milyonus`|

## 星数曲线

```mermaid
xychart-beta
    title "ayazelrico/Milyonus-Agent-5.5 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-23"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-29 20 → 2026-12-23 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 low · 依据 README sha `a35d61589277` · [字段定义](../../DATASET.md)*
