# esmworks/openrustbot

⭐ 20 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/esmworks/openrustbot) · [官网](https://www.openrustbot.com) · 个人维护

**自托管 AI 机器人团队应用：多端触达、Claude Code 等驱动**

用 Rust 编写的自托管应用，把多个 AI agent 以机器人的形式运行在用户自己的服务器或电脑上。每个机器人通过 Claude Code、Codex、codezal 等 agent CLI 工作，拥有独立文件夹、笔记、技能与例程，可浏览网页并使用独立的沙盒 Linux 桌面。用户通过桌面应用（macOS/Windows/Linux）、iPhone 应用或 Telegram、Slack、Discord、Teams 触达机器人。提供安装脚本、systemd 服务与 Docker Compose 部署；自述由 Electron 重写为 Rust，给出内存与体积对比。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个机器人运行 Claude Code、Codex 或 codezal agent CLI，读写代码、跑测试并开 PR
- 机器人可使用各自独立的沙盒 Linux 桌面与浏览器
- 桌面/iphone 应用与 Telegram、Slack、Discord、Teams 多端接入
- 提供 Ubuntu/Debian 一键安装脚本与 Docker Compose 部署

## 适用场景

- 在自己的服务器上托管一支按例程与邮件触发工作的机器人团队
- 让编码机器人读代码、修 bug 并开 pull request
- 通过 Telegram/Discord 等聊天应用随时随地访问自己的机器人

## 场景标签

`GUI 自动化` `编码 Agent` `AI 助手` `知识库管理` · 领域:效率与自动化

## 证据(README 行号)

> L21: OpenRustBot runs AI agents as bots, on a server of your own or on your own computer. Each bot works through an agen
> L26: They run on the Claude, ChatGPT, Copilot or Gemini plan you already have, ask before they do anything that matters,

## 星数曲线

```mermaid
xychart-beta
    title "esmworks/openrustbot 星数(近 5 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 11 --> 21
    line [12, 16, 19, 20, 20]
```

2026-12-28 12 → 2027-01-02 20（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `6901259acd9d` · [字段定义](../../DATASET.md)*
