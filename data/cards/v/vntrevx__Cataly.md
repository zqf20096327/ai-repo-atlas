# vntrevx/Cataly

⭐ 45 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/vntrevx/Cataly) · [官网](https://cataly.dev) · 个人维护

**通过 Discord/Telegram/Slack 远程操作本机 OMP 编码代理的桥接程序**

Cataly 是一个本地运行的 hub 进程，把用户自己的 OMP（编码代理）接入 Discord、Telegram 或 Slack：聊天中下达指令，由本机长驻 OMP 会话执行，结果（回答、文件、截图）回传到频道。关键机制包括 Discord 内的权限审批卡片、自动更新的 #cataly-ops 状态面板、可选的语音通话（经 Twilio/韩国电信线路，有每日时长与费用上限）、SSH 远程机器上的任务执行，以及风险操作一律等待用户确认。需 OMP 19.1.1+，支持 Linux/macOS/Windows，自带签名校验与版本回滚。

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

- 聊天频道下达指令，本机 OMP 会话执行并回传结果
- 权限审批与问题卡片，风险操作等待用户确认
- #cataly-ops 实时面板展示负载、会话与用量
- 可选语音通话与 SSH 远程机器执行

## 适用场景

- 在手机聊天软件里远程指挥家中的编码代理干活
- 通过审批按钮逐项确认代理的风险操作
- 把任务派发到自己名下的其他机器上运行

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  Cataly is one small program that puts your own OMP on
> L79: 2. **Your OMP does the work.** Cataly answers through one long-running OMP session.
> L43: - **OMP as it ships.** Cataly runs stock OMP with no patches, so OMP updates reach

## 星数曲线

```mermaid
xychart-beta
    title "vntrevx/Cataly 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-24"]
    y-axis "stars" 42 --> 44
    line [43, 43]
```

2026-12-23 43 → 2026-12-24 43（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `755211175937` · [字段定义](../../DATASET.md)*
