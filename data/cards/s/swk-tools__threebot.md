# swk-tools/threebot

⭐ 76 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/swk-tools/threebot) · [官网](https://bot.swk.tools/) · 组织维护

**自托管个人 AI agents 应用：在自己机器和订阅上运行 Bot**

基于 T3 Code 构建的开源自托管个人 AI agents 应用。每个 Bot 是一个长驻的 T3 线程，带头像、Markdown 记忆文件、定时例程、加密登录保管库、可连接应用（Gmail/GitHub/Slack 等），并配有一个可安装到手机的消息 PWA。Bot 运行在 T3 Code 所支持的模型与 agent 上（如 Claude、Codex、本地模型等），Threebot 自身不转售 AI，复用用户已有的 T3 Code 订阅。安装脚本后以 `threebot up` 启动为后台服务，浏览器访问 127.0.0.1:3780，无需数据库，无 Bot 仅是文件夹加 T3 工程。README 声明项目处于早期阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每个 Bot 是长驻 T3 线程：记忆、定时例程、加密 Vault、独立决策
- 可安装到手机的 PWA 消息应用，支持通知、搜索与 @Bot
- 远程访问一键配置：Tailscale / Cloudflare / 自有域名+Google 登录
- 运行在 T3 Code 已接入的 provider 与本地模型上

## 适用场景

- 在自己机器上托管一个有记忆、会定时干活的个人 AI 助手
- 通过手机消息应用随时与家中的 Bot 对话
- 让 Bot 连接 Gmail/GitHub/Slack 代办事务

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L11: **Threebot** is an open-source, self-hosted personal AI agents app built on T3 Code. Think Grok Bot, but you host i
> L13: An open-source alternative to Grok Bot, OpenClaw, and hosted personal AI assistants: each Bot is a long-lived T3 th
> L92: - **A messaging app.** An installable PWA built for phones, with notifications, search, themes and `@` mentions of 

## 星数曲线

```mermaid
xychart-beta
    title "swk-tools/threebot 星数(近 6 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07"]
    y-axis "stars" 62 --> 77
    line [63, 66, 70, 72, 73, 76]
```

2026-11-30 63 → 2026-12-07 76（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `50338704bd3a` · [字段定义](../../DATASET.md)*
