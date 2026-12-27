# yc-software/qm

⭐ 16,721 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/yc-software/qm) · [官网](https://labs.ycombinator.com/qm) · 组织维护

**团队在 Slack/Web 中自托管常驻 agent 的运行框架**

QM 是面向团队的多用户 agent harness：成员在 Slack 或 Web 应用中给 agent 发消息，让其执行沙箱内命令、调用连接工具、发布内部 Web 应用及运行定时/webhook 任务。每个人员、频道与 bot 拥有隔离作用域（记忆、文件、权限、crons、按需沙箱），Postgres 保存会话与状态，核心以 TypeScript 运行在 Node/Fastify 上，经 Pi 多 provider 循环调用模型。支持 Docker 本地部署及 AWS/Render/Fly.io 目标，提供 strict/auto/dangerous 三级安全姿态与命令审批、内容筛查。README 声明其为早期实验性软件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.1 天,年发版 22,21 位贡献者
- 涨星:近 1 天 **+11**(自 20261016 起算)
- 平台:WEB · 协议:—

## 能力要点

- Slack 与 Web 双入口，身份/记录/设置跨端同步
- 每作用域隔离的内存、文件、权限与按需 Docker 沙箱
- 通过 MCP 或可选 Composio 接入外部服务，技能按 grant 共享
- 三级安全姿态、命令审批与内容筛查（off/observe/enforce）

## 适用场景

- 团队在 Slack 里让 agent 跑仓库测试、处理 PR 与频道更新
- 自托管常驻 agent，使用自己的模型 key 与基础设施
- 为内部人员构建并发布定制 Web 小工具
- 用 crons/webhook 让 agent 在无人值守时做收件箱分诊

## 场景标签

`AI 助手` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: **A multiplayer agent harness for teams in Slack and on the web.**
> L13: Teammates message QM in Slack or the web app to run code, query connected tools, publish internal web apps, and aut
> L80: Every turn runs through a headless core backed by Postgres (sessions, memory, run queue, and durable state). Core r

## 星数曲线

```mermaid
xychart-beta
    title "yc-software/qm 星数(近 26 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 15715 --> 16808
    line [15806, 15877, 16047, 16129, 16166, 16201, 16257, 16353, 16414, 16505, 16574, 16595, 16600, 16610, 16620, 16634, 16644, 16659, 16671, 16681, 16688, 16696, 16701, 16707, 16714, 16717]
```

2026-11-28 15,806 → 2026-12-27 16,717（+911）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `e0e9c022eef7` · [字段定义](../../DATASET.md)*
