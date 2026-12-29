# vntrevx/Cataly

⭐ 45 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/vntrevx/Cataly) · [官网](https://cataly.dev) · 个人维护

**通过 Discord/Telegram/Slchat 遥控本机 OMP 编码代理的桥接程序**

Cataly 是一个单一签名二进制程序，把用户自己安装的 OMP（编码代理）接入 Discord、Telegram 或 Slack：用户在聊天中下达指令，本机常驻的 Cataly hub 进程驱动一个长运行 OMP 会话执行工作，结果（回答、文件、截图）返回聊天室。关键机制包括权限审批卡片、自动刷新的运维面板、语音通话与电话问询（经用户自有 Twilio/한국AI통신 账户）、跨机器 SSH 执行。限制：默认不主动寻找任务、无合并门控、危险操作需用户确认，需要 OMP 19.1.1 或更新版本。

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

- 权限审批卡片与自由文本问答卡，危险操作等待用户确认
- #cataly-ops 实时面板：主机负载、会话、provider 用量
- 语音通话与未响应时的电话问询（用户自有 Twilio 账户）
- 经 SSH 在用户其他机器上运行任务，离线挂起、恢复续跑

## 适用场景

- 在手机聊天中远程给本机编码代理派活并审批权限
- 通过 Discord 语音直接与代理对话
- 让代理任务在断线或重启后自动恢复

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  Cataly is one small program that puts your own OMP on
> L79: 2. **Your OMP does the work.** Cataly answers through one long-running OMP session.
> L43: - **OMP as it ships.** Cataly runs stock OMP with no patches, so OMP updates reach

## 星数曲线

```mermaid
xychart-beta
    title "vntrevx/Cataly 星数(近 3 点)"
    x-axis ["2026-12-23", "2026-12-25", "2026-12-29"]
    y-axis "stars" 42 --> 46
    line [43, 45, 45]
```

2026-12-23 43 → 2026-12-29 45（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `07e130edaf4e` · [字段定义](../../DATASET.md)*
