# swk-tools/threebot

⭐ 133 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/swk-tools/threebot) · [官网](https://threebot.dev/) · 组织维护

**自托管的个人 AI Agent 应用：用已有订阅在本地运行**

基于 T3 Code 构建的开源自托管个人 AI Agent 应用。每个 Bot 是一个长期存在的 T3 线程，具有头像、Markdown 记忆文件、定时例程、加密登录保险库（Vault）、可连接的应用（Gmail/GitHub/Slack 等），以及可安装到手机的消息 PWA。浏览器应用只与 Node 网关通信，网关再与 T3 Code 交互，无数据库。需要同机安装 T3 Code 并登录 provider，Bot 运行在 T3 Code 所支持的模型/工具之上；项目处于早期状态，依赖 T3 Code 0.1.6+。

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

- 每个 Bot 是带记忆、定时例程与加密登录保险库的长期 T3 线程
- 可安装的 PWA 消息应用，支持通知、搜索与 @Bot
- 通过 Tailscale/Cloudflare/自有域名一键配置远程手机访问
- 无需额外付费，Bot 使用用户已有的 T3 Code 订阅或本地模型

## 适用场景

- 在自有机器上运行个人 AI 助手，不把数据交给托管服务
- 为 Bot 配置每日定时例程自动执行任务
- 在手机上与家中自托管的 Bot 对话
- 让 Bot 使用加密保险库中的凭据登录网站操作应用

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L11: **Threebot** is an open-source, self-hosted personal AI agents app built on T3 Code. Think Grok Bot, but you host i
> L74: A Bot is a T3 thread, so it runs on whatever T3 Code runs: Claude, Codex, Cursor, Grok Build, OpenCode, Antigravity
> L104: The browser app talks only to a small Node gateway, and the gateway talks to T3 Code. There is no database: a Bot 

## 星数曲线

```mermaid
xychart-beta
    title "swk-tools/threebot 星数(近 14 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 56 --> 140
    line [63, 66, 70, 72, 73, 76, 79, 103, 109, 113, 116, 124, 131, 133]
```

2026-11-30 63 → 2026-12-17 133（+70）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `9326d2a3b0d8` · [字段定义](../../DATASET.md)*
