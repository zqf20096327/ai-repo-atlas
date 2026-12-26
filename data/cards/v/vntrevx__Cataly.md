# vntrevx/Cataly

⭐ 45 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/vntrevx/Cataly) · [官网](https://cataly.dev) · 个人维护

**把你的 OMP 编码代理接入 Discord/Telegram/Slach 的桥接程序**

一个本地运行的桥接程序（Rust 编写，经 npm/Bun/安装脚本分发单二进制）：在 Discord、Telegram、Slack 中收消息并驱动用户自己的 OMP 会话执行。提供审批按钮卡片、#cataly-ops 实时状态面板、Discord 语音通话、经 SSH 在其他机器执行任务，以及 GitHub 仓库/PR、配额、备份、健康检查等定时任务通知。危险操作默认等待用户确认；电话功能需自备 Twilio/한국AI통신 账号，默认关闭。要求 OMP 19.1.1 以上。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 在 Discord/Telegram/Slack 中以审批卡片方式确认代理的危险操作
- #cataly-ops 面板实时显示主机负载、会话与 provider 用量
- 支持 Discord 语音通话与电话提醒（自备 Twilio 账号，默认关闭）
- 经 SSH 在用户自己的其他机器上执行任务，离线时挂起

## 适用场景

- 在聊天软件里远程指挥自己机器上的编码代理干活
- 代理执行合并、发布等风险动作前需要人工点按钮批准
- 通过电话接收阻塞性提问并口头回复以继续任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  Cataly is one small program that puts your own OMP on
> L79: 2. **Your OMP does the work.** Cataly answers through one long-running OMP session.
> L123: - OMP 19.1.1 or newer.

## 星数曲线

```mermaid
xychart-beta
    title "vntrevx/Cataly 星数(近 3 点)"
    x-axis ["2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 42 --> 46
    line [43, 45, 45]
```

2026-12-23 43 → 2026-12-26 45（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `54b1a56a8de0` · [字段定义](../../DATASET.md)*
