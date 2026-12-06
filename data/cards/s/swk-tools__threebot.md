# swk-tools/threebot

⭐ 73 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/swk-tools/threebot) · [官网](https://bot.swk.tools/) · 个人维护

**自托管个人 AI Agent 应用：在自有机器上运行常驻 Bot**

基于 T3 Code 构建的开源自托管个人 AI Agent 应用：每个 Bot 是一个长生命周期 T3 线程，带头像、Markdown 记忆文件、定时例程、加密登录保险库、连接应用（Gmail/GitHub/Slack）以及可安装到手机的 PWA 消息应用。Bot 运行在 T3 Code 已登录的订阅或本地模型上，产品本身不转售 AI 服务；需同一机器安装 T3 Code 与 Node 22.18+。提供 macOS/Linux 安装脚本、Windows 安装包与源码运行方式，作为后台服务运行于 127.0.0.1:3780。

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

- 每个 Bot 为长生命周期 T3 线程，含 Markdown 记忆与定时例程
- 加密 Vault：Bot 可向网站输入密码但不读取密码
- 可安装 PWA 消息应用，支持通知、搜索与 @ 提及
- 远程访问支持 Tailscale、Cloudflare 与自有域名+Google 登录

## 适用场景

- 在自己机器上运行常驻个人助理 Bot，复用已有 AI 订阅
- 为 Bot 配置定时例程处理每日任务
- 通过手机 PWA 与家中运行的 Bot 对话
- 给 Bot 托管网站登录凭据并限制其询问范围

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L11: **Threebot** is an open-source, self-hosted personal AI agents app built on T3 Code. Think Grok Bot, but you host i
> L74: A Bot is a T3 thread, so it runs on whatever T3 Code runs: Claude, Codex, Cursor, Grok Build, OpenCode, Antigravity
> L104: The browser app talks only to a small Node gateway, and the gateway talks to T3 Code. There is no database: a Bot 

## 星数曲线

```mermaid
xychart-beta
    title "swk-tools/threebot 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06"]
    y-axis "stars" 62 --> 74
    line [63, 66, 70, 72, 73]
```

2026-11-30 63 → 2026-12-06 73（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `2852963b0bbe` · [字段定义](../../DATASET.md)*
