# jeseul-inc/solosquad

⭐ 29 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/jeseul-inc/solosquad) · 组织维护

**单人创始人的 Discord 多 agent 团队系统：1 Chief+14 agent 分工干活**

以单个 npm 包分发的 24/7 AI 助手系统，面向 solo founder、小团队与多职者。通过 Discord bot 接收消息，Chief 作为唯一面向用户的 agent 将任务路由到 4 个团队共 14 个 agent（agent-as-tools 层级编排），并运行每日定时任务（cron）。采用基于文件的 JSONL 记忆、按组织隔离、6+1 阶段决策循环，技术栈为 TypeScript + Node.js 20+，以 Claude Code 作为 AI 引擎。支持 Windows/macOS/Linux，提供 Docker、launchd/NSSM、VPS 等 24/7 托管方式；v2 引擎（Python）正在开发中未发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 层级 orchestrator-workers 拓扑：Chief 分解委派并保留综合步骤，委派图为 DAG
- Discord bot + 定时 cron + 单命令 `solosquad start` 一体运行（bot/调度器/监督进程）
- research 工作流：假设验证、盲测回评、数值 eval，可无人值守运行 8h+
- 按组织的记忆隔离与 JSONL 文件记忆、会话迁移与人工审核门控

## 适用场景

- 一个人创业时通过 Discord 指挥虚拟团队完成产品与工程任务
- 用定时 cron 自动执行每日运营与研究流程
- 在服务器上 24/7 托管多工作区/多组织的 agent 团队

## 场景标签

`多智能体` `AI 助手` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L5: > A 24/7 AI assistant system for solo founders, small teams, and n-jobbers — Discord bot + scheduled crons + team-ba
> L7: Running a company alone doesn't mean working alone. SoloSquad gives you a virtual team — **1 Chief** (the only user-
> L28: **Stack:** TypeScript + Node.js 20+ · Claude Code as the AI engine · file-based memory (JSONL)

## 星数曲线

```mermaid
xychart-beta
    title "jeseul-inc/solosquad 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-02"]
    y-axis "stars" 28 --> 30
    line [29, 29]
```

2026-11-29 29 → 2026-12-02 29（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `84cd356f7acc` · [字段定义](../../DATASET.md)*
