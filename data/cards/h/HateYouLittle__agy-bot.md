# HateYouLittle/agy-bot

⭐ 3 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/HateYouLittle/agy-bot) · [官网](https://agy.wdshare.men) · 个人维护 · 中文 README

**把官方 Antigravity CLI 变成多机器人多 IM 的常驻 AI 团队网关**

基于官方 Google Antigravity CLI（`agy acp`）的 TypeScript 网关，驱动多个隔离工作区的 bot 接入飞书（Card 2.0 流式卡片、Live CoT）、微信（iLink 长轮询）与 Telegram，附本地 Web 控制台与外部 Webhook。每个 bot 拥有独立 SOUL/MEMORY 与 SQLite 状态库，通过 hermes-memory MCP 提供长期记忆，支持审批制的技能/规则自我演进（Git 快照与回滚）、原生 Cron 调度与配额监控告警。需 Node.js ≥22.13 与已登录的 agy CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 bot 隔离工作区 + acp-proxy 共享大脑，桌面/IDE 客户端可复用同一记忆
- 飞书 Card 2.0 流式卡片（26KB 分块、停止按钮、Live CoT）与微信/Telegram 长轮询适配
- hermes-memory MCP 长期记忆、治理压缩与审批式自我演进（Git 快照 + /rollback）
- 原生 Cron 调度与 /usage /quota 配额告警，systemd/launchd 服务管理

## 适用场景

- 在飞书/微信/Telegram 上以对话方式运营多个 AI 助手
- 为团队 bot 建立长期记忆与技能自我演进流程
- 通过 Cron 定时任务与配额告警实现主动式通知

## 场景标签

`Agent 记忆` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Turn official Google Antigravity CLI (`agy`) into your 24/7 multi-bot, multi-IM, self-evolving AI team.**
> L17: > `agy-bot` strictly drives unmodified official Antigravity CLI commands (`agy acp`, `agy -p --output-format json`,
> L44:  - **Shared-Brain Stdio ACP Proxy (`agy-bot acp-proxy <botId>`)**: Exposes a bot's isolated workspace, `SOUL.md`/`U

## 星数曲线

```mermaid
xychart-beta
    title "HateYouLittle/agy-bot 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `9a2e07f046a6` · [字段定义](../../DATASET.md)*
