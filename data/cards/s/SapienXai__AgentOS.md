# SapienXai/AgentOS

⭐ 143 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/SapienXai/AgentOS) · [官网](https://agentos.sapienx.app/) · 个人维护

**OpenClaw 的数字员工控制台：集中管理 agent、任务与审批**

AgentOS 是构建在 OpenClaw 运行时之上的开源操作层，以 Next.js/React/TypeScript 应用形式提供。用户可创建工作区与数字 worker，为其配置身份、上下文、记忆、策略、工具与模型访问；以即时、定时、周期或一次性方式分派任务；检视运行活动、transcript、输出、token 用量与生成文件；通过审批机制保持人对敏感操作的控制。OpenClaw 负责 Gateway、agent 运行时与执行原语，AgentOS 不替代 OpenClaw，只提供其上的人类操作界面与诊断控制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 集中管理多个 OpenClaw agent 的工作区、任务与运行状态
- worker 构建器可配置身份、模型、心跳、文件访问与网络策略
- 任务支持即时、cron 定时、间隔与未来一次性执行
- 提供 CLI（npm/shell 安装器）、OpenClaw 插件与 Railway 部署模板

## 适用场景

- 把多个 AI agent 组成团队并按项目工作区组织协作
- 需要审批与审计机制管控 agent 的敏感操作
- 检视 agent 任务的运行记录、token 消耗与产出文件
- 通过 Railway 一键部署含浏览器 worker 的 agent 运行环境

## 场景标签

`多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L8:  AgentOS is an open-source operating layer for building and running teams of digital workers.
> L11:  Powered by OpenClaw as the agent runtime.
> L263: AgentOS does not replace OpenClaw. OpenClaw is the kernel; AgentOS is the human operating layer above it.

## 星数曲线

```mermaid
xychart-beta
    title "SapienXai/AgentOS 星数(近 12 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-12", "2026-11-16", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-06"]
    y-axis "stars" 128 --> 144
    line [129, 133, 134, 136, 137, 138, 139, 140, 141, 142, 143, 143]
```

2026-11-06 129 → 2026-12-06 143（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `6fb8d6031564` · [字段定义](../../DATASET.md)*
