# SapienXai/AgentOS

⭐ 150 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/SapienXai/AgentOS) · [官网](https://agentos.sapienx.app/) · 个人维护

**给运营 AI 数字员工团队的控制台，统一管理 agent/任务/模型/审批**

AgentOS 是构建在 OpenClaw 运行时之上的开源操作层（Next.js/React/TypeScript/pnpm），面向需要同时管理多个数字员工的人工操作者。提供工作区与 worker 创建（身份、上下文、记忆、策略、模型接入）、任务派发（即时/cron/定时/一次性）、运行时可见性（转录、输出、token 用量、产出文件）、渠道与浏览器账号接入，以及审批、诊断与回滚等控制面。通过 Railway 模板部署或 CLI 安装；OpenClaw 缺失时显示显式配置状态而非伪造数据。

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

## 能力要点

- 以工作区/worker/任务为单位组织多个数字员工，支持即时、cron、间隔与定时派发
- 检查运行时活动、转录、token 用量与产出文件，并保留人工审批边界
- 通过 Setup Center 连接模型 provider 并验证就绪状态
- 提供 ClawHub 官方 OpenClaw 插件，委托调用同一 AgentOS CLI

## 适用场景

- 为多个项目创建带独立上下文与工具权限的数字员工工作区
- 按计划调度周期性 agent 任务并跟踪其执行历史与产出
- 在人工审批与诊断可见的前提下逐步放开 agent 自治程度

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L8:  AgentOS is an open-source operating layer for building and running teams of digital workers.
> L11:  Powered by OpenClaw as the agent runtime.
> L263: AgentOS does not replace OpenClaw. OpenClaw is the kernel; AgentOS is the human operating layer above it.

## 星数曲线

```mermaid
xychart-beta
    title "SapienXai/AgentOS 星数(近 14 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23"]
    y-axis "stars" 137 --> 151
    line [138, 139, 140, 141, 142, 143, 144, 145, 146, 147, 148, 149, 150, 150]
```

2026-11-24 138 → 2026-12-23 150（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `d14f6738240e` · [字段定义](../../DATASET.md)*
