# yc-software/qm

⭐ 16,574 · TypeScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/yc-software/qm) · [官网](https://labs.ycombinator.com/qm) · 组织维护

**自托管的团队多用户 agent 运行框架，接入 Slack 与网页**

面向团队的多人 agent 框架：成员在 Slack 或网页应用中向 agent 发消息，可运行代码、查询已连接工具、发布内部 web 应用、执行定时任务与 webhook 触发的工作。每个人、频道、共享聊天与 bot 各有隔离作用域（记忆、文件、权限、定时任务与按需沙箱），Postgres 存储会话与状态，模型调用使用自选 provider 的自持密钥。通过 npm 包脚手架 Docker 部署，亦提供 AWS/Render/Fly.io 目标与托管选项；README 自述为早期实验性软件，隔离与审批属于纵深防御而非硬化的多租户边界。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.1 天,年发版 22,21 位贡献者
- 涨星:近 1 天 **+11**(自 20261016 起算)
- 平台:WEB · 协议:—

## 能力要点

- Slack 与网页双入口，身份/转录/设置跨界面保持
- 按人/频道/bot 的隔离作用域：记忆、文件、权限、crons、沙箱
- 三档安全态势（Strict/Auto/Dangerous）与内容筛查、命令审批策略
- 自托管于自有基础设施，模型密钥自持

## 适用场景

- 团队在 Slack 中让 agent 跑仓库测试、处理 PR 与值班收件箱
- 发布仅限内部人员或能力链接访问的内部小应用
- 配置定时任务与 webhook 自动化
- 在自有云上以自己的模型密钥运行团队 agent

## 场景标签

`Agent 框架` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L3: **A multiplayer agent harness for teams in Slack and on the web.**
> L13: Teammates message QM in Slack or the web app to run code, query connected tools, publish internal web apps, and aut
> L78: Every turn runs through a headless core backed by Postgres (sessions, memory, run queue, and durable state). Core r

## 星数曲线

```mermaid
xychart-beta
    title "yc-software/qm 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 15602 --> 16662
    line [15690, 15698, 15700, 15709, 15715, 15728, 15740, 15746, 15749, 15759, 15761, 15772, 15790, 15797, 15806, 15877, 16047, 16129, 16166, 16201, 16257, 16353, 16414, 16505, 16574, 16574]
```

2026-11-12 15,690 → 2026-12-11 16,574（+884）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `f80f60f779ce` · [字段定义](../../DATASET.md)*
