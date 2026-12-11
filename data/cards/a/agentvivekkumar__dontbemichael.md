# agentvivekkumar/dontbemichael

⭐ 1,245 · TypeScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/agentvivekkumar/dontbemichael) · [官网](https://dontbemichael.com) · 个人维护

**给小企业的本地多 Agent 办公室，跑在 Claude Code 上**

一款 Electron 桌面应用，把小企业的各职能（财务、客服、销售、市场等）建成一间由 AI 员工组成的办公室：Michael 担任主管负责分派工作，每个成员是独立的 Claude Code agent，有自己的文件夹、记忆与邮箱权限。全部在本地运行，使用用户已有的 Claude 订阅或 Anthropic API key。核心机制包括按角色分配 IMAP 邮箱、三级发送权限（直接发送/审批后发送/仅草稿）、定时任务、Needs you 审批看板与循环失败熔断。目前仅支持 macOS 和 Windows 11，Outlook/Microsoft 365 尚未支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每个团队成员是带独立文件夹与记忆的 Claude Code agent，Michael 统一分派工作
- 按成员分配 Gmail/IMAP 邮箱，发送权限分 Can send/Send on approval/Draft only 三级
- 背景整理的持久记忆：合并更新用户偏好与任务步骤
- 熔断机制：循环或持续失败的成员被引导、暂停直至停止

## 适用场景

- 让 AI 员工分角色处理客服、销售、财务等业务邮箱
- 审批制下让助手起草邮件、由我确认后再发出
- 给支持邮箱设每小时定时检查的自动化任务

## 场景标签

`多智能体` `AI 助手` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L14: Every team member is an AI agent with a clear job, its own folder, and its own memory. Everything
> L37: Don't Be Michael is a desktop app that runs a small office of AI team members for your business.
> L177: suggests a starter team: you pick who joins and where each one works. The last step, Get Michael ready, installs C

## 星数曲线

```mermaid
xychart-beta
    title "agentvivekkumar/dontbemichael 星数(近 15 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 525 --> 1310
    line [590, 591, 594, 595, 596, 595, 594, 593, 592, 594, 593, 592, 793, 1245, 1245]
```

2026-11-12 590 → 2026-12-11 1,245（+655）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `eefeb6ccf0d5` · [字段定义](../../DATASET.md)*
