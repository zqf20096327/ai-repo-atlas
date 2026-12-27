# vntrevx/Cataly

⭐ 45 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/vntrevx/Cataly) · [官网](https://cataly.dev) · 个人维护 · 中文 README

**把你的 OMP 编码代理接入 Discord/Telegram/Slack 的桥接程序**

Cataly 是一个运行在用户本机的单一程序（hub），把用户自己的 OMP 会话接入 Discord、Telegram 或 Slack：在聊天中发消息即驱动本机上的 OMP 工作，权限请求以按钮卡片形式出现，等待用户批准。提供 #cataly-ops 实时面板（主机负载、会话与用量状态）、语音通话、跨机器 SSH 执行、定时任务通知等。运行官方未修改的 OMP，要求 OMP 19.1.1 以上；语音与电话功能需用户自己的 Twilio/OpenAI 等账号，且默认关闭。0.2.0 起为新产品，旧版不迁移设置。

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

- 权限批准卡片：OMP 请求以按钮卡片出现在 Discord，由用户点击或回复放行
- #cataly-ops 实时面板汇总主机负载、会话与 provider 用量
- 支持 Discord 语音通话与 unanswered 问题的电话外呼（默认关闭，走用户自有 Twilio/通话账号）
- 单一签名二进制，自更新并在新版本无响应时回滚；core 精简版可省略语音与面板

## 适用场景

- 在 Discord 聊天里远程指挥本机的 OMP 编码代理干活
- 跨多台自己的电脑（SSH）分发代理任务
- 代理被问题卡住时通过电话收到提醒并远程答复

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
    x-axis ["2026-12-23", "2026-12-25", "2026-12-27"]
    y-axis "stars" 42 --> 46
    line [43, 45, 45]
```

2026-12-23 43 → 2026-12-27 45（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `a7ecce3f9836` · [字段定义](../../DATASET.md)*
