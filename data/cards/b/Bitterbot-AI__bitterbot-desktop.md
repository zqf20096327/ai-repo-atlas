# Bitterbot-AI/bitterbot-desktop

⭐ 2,489 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Bitterbot-AI/bitterbot-desktop) · [官网](https://bitterbot.ai) · 组织维护

**本地优先的个人 AI 代理：持久记忆、Dream 引擎与自验证技能**

运行在用户自己机器上的开源个人代理（MIT 许可）：跨对话保留上下文，通过浏览器自动化、代码执行和 WhatsApp/Telegram/Discord/Slack 等渠道工作。会话间隙由 Dream Engine 执行 11 种记忆整理模式（压缩、模拟、蒸馏、好奇心检索等）；学习管道生成的技能需在保留任务上通过统计验证、金丝雀与回归监控才能晋升。记忆以文件与 SQLite 存于本地磁盘，可选任意支持的模型。安装脚本自带 Node 运行时；Windows 需 WSL2。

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

- 11 种 Dream Engine 记忆整理模式，默认每 2 小时运行
- 技能晋升需在保留任务上通过确定性检查与统计验证
- 记忆/身份/技能以文件与 SQLite 存储，可查看备份
- 支持 WhatsApp、Telegram、Discord、Signal、Slack、邮件等多渠道

## 适用场景

- 带历史上下文的个人研究助理
- 定时汇总项目任务并推送到聊天应用
- 让代理读写本地文件并生成报告
- 在朋友间通过 Circles 连接各自独立的代理

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L6:  A personal agent with living memory, a dream engine, and skills that have to prove themselves.
> L27: Bitterbot runs on your machine, remembers context across conversations, and works through a real browser, code exec
> L31: Your agent's memory, identity, and skills live in files and SQLite on your disk. Inspect them. Back them up. Choose

## 星数曲线

```mermaid
xychart-beta
    title "Bitterbot-AI/bitterbot-desktop 星数(近 14 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2479 --> 2490
    line [2482, 2483, 2485, 2482, 2481, 2482, 2481, 2480, 2481, 2483, 2485, 2486, 2488, 2489]
```

2026-11-26 2,482 → 2026-12-25 2,489（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `499d5f8cb690` · [字段定义](../../DATASET.md)*
