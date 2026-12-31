# Bitterbot-AI/bitterbot-desktop

⭐ 2,489 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Bitterbot-AI/bitterbot-desktop) · [官网](https://bitterbot.ai) · 组织维护

**本地运行的个人 AI agent：持久记忆、Dream Engine 与技能学习管线**

MIT 许可的桌面/服务器端个人 agent：在本机运行，通过文件与 SQLite 存储记忆、身份与技能，支持自选模型。提供 Control UI 及 WhatsApp/Telegram/Discord/Signal/Slack/邮件等多渠道对话，配套浏览器自动化、代码执行、定时任务。Dream Engine 默认每 2 小时执行记忆巩固（Replay/压缩/知识图谱等 10 余种模式）；技能经演化管线在保留任务上评测、金丝雀验证后才被提升。安装需 Node 18+ 或自带运行时的安装脚本，Windows 走 WSL2。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 记忆以文件与 SQLite 存于本地磁盘，可检查与备份
- Dream Engine 多模式记忆巩固与预算/空闲门控
- 技能需经保留集评测与金丝雀期统计验证才提升
- 支持 Control UI、终端 CLI 与多个聊天渠道接入

## 适用场景

- 跨会话保留项目上下文的个人研究助理
- 通过聊天应用接收定时任务报告
- 在自有硬件上运行可掌控记忆的个人 agent

## 场景标签

`Agent 记忆` `浏览器自动化` `聊天机器人` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L6:  A personal agent with living memory, a dream engine, and skills that have to prove themselves.
> L27: Bitterbot runs on your machine, remembers context across conversations, and works through a real browser, code exec
> L29: Between conversations, it **dreams**: consolidating memories, preparing grounded briefs, and feeding a learning pip

## 星数曲线

```mermaid
xychart-beta
    title "Bitterbot-AI/bitterbot-desktop 星数(近 11 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-31"]
    y-axis "stars" 2479 --> 2490
    line [2481, 2482, 2481, 2480, 2481, 2483, 2485, 2486, 2488, 2489, 2489]
```

2026-12-01 2,481 → 2026-12-31 2,489（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `3f7bb3740b79` · [字段定义](../../DATASET.md)*
