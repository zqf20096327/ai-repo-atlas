# Bitterbot-AI/bitterbot-desktop

⭐ 2,490 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Bitterbot-AI/bitterbot-desktop) · [官网](https://bitterbot.ai) · 组织维护

**本地运行的持久记忆个人 AI agent（桌面/网关应用）**

Bitterbot 是开源的个人 AI agent：运行在用户自己的机器上，跨对话保留记忆，通过浏览器自动化、代码执行和已有聊天渠道（Control UI、WhatsApp、Telegram、Discord、Signal、Slack、邮件）完成任务。关键机制包括：基于文件与 SQLite 的本地记忆存储（语义检索、知识图谱、canonical-facts 账本）、每 2 小时默认运行一次的 Dream Engine 后台整理循环（重放、压缩、模拟、蒸馏等模式），以及将候选技能先测试再晋升的学习管线；另可通过 Circles 连接他人 agent、用 Soapbox Compute 借用社区 CPU/GPU。安装需 macOS/Linux/WSL2，Windows 原生不支持。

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

- 记忆以文件与 SQLite 存储在本地磁盘，可检查、备份、迁移
- Dream Engine 定期整理记忆，含模拟、外推、技能蒸馏等 11 种模式
- 技能以假设形式生成，须在保留任务上通过统计检验才被晋升
- 多渠道接入：Control UI、WhatsApp、Telegram、Discord、Signal、Slack、邮件

## 适用场景

- 让 agent 记住项目背景与偏好，跨会话持续推进工作
- 定时任务：如每周五自动汇总项目任务并发到 Telegram
- 在真实文件上做数据核对与报告撰写
- 通过 Circles 与信任的人的 agent 协作

## 场景标签

`Agent 记忆` `浏览器自动化` `聊天机器人` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L6:  A personal agent with living memory, a dream engine, tested skills, and optional community compute.
> L28: Bitterbot runs on your machine, remembers context across conversations, and works through a real browser, code exec
> L34: Your agent's memory, identity, and skills live in files and SQLite on your disk. Inspect them. Back them up. Choose

## 星数曲线

```mermaid
xychart-beta
    title "Bitterbot-AI/bitterbot-desktop 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-24", "2026-12-25", "2027-01-02"]
    y-axis "stars" 2479 --> 2490
    line [2482, 2481, 2480, 2481, 2483, 2485, 2486, 2488, 2489, 2489]
```

2026-12-03 2,482 → 2027-01-02 2,489（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `fcd6159f3c57` · [字段定义](../../DATASET.md)*
