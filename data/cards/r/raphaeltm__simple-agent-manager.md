# raphaeltm/simple-agent-manager

⭐ 73 · TypeScript · AGPL-3.0 · 推送 2026-11-28 · [GitHub](https://github.com/raphaeltm/simple-agent-manager) · [官网](https://www.simple-agent-manager.org/) · 组织维护

**自托管云平台上并行管理多个编码 agent 的协调工具**

SAM 是在自有云 VM 上运行多个编码 agent 的自托管协调平台：每个任务分配独立 dev container（基于仓库 .devcontainer 构建），控制平面运行在 Cloudflare Workers（D1/Durable Objects/KV/R2），VM 运行在用户自己的云账号（Hetzner/Scaleway/GCP 等）。支持 agent 间消息传递、多级派生子任务、依赖工作流、GitHub 事件/Webhook 触发、手机浏览器查看与回复。需 Cloudflare Workers Paid 计划，通过 fork 的 GitHub Actions 部署，AGPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个任务独立 dev container，含 Docker、git 与独立分支，空闲 VM 自动回收
- agent 间通信工具集：dispatch_task、wait_for_subtasks、start_workflow_run 等
- 同一项目并排运行 Claude Code、Codex、Gemini CLI、OpenCode、Amp 等 agent
- Schedules、GitHub 事件与 webhook 自动触发 agent 任务

## 适用场景

- 在自己的云账号上并行跑多个编码 agent 处理不同任务
- 让 lead agent 拆分工作、分派 helper 并汇总审查结果
- 夜间依赖升级等定时任务与新 issue 自动处理
- 通过手机查看和回复正在工作的 agent

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Run a fleet of coding agents on your own cloud.
> L45: - `dispatch_task` starts a helper with a brief, a profile, and a branch.

## 星数曲线

```mermaid
xychart-beta
    title "raphaeltm/simple-agent-manager 星数(近 6 点)"
    x-axis ["2026-10-28", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-30"]
    y-axis "stars" 66 --> 74
    line [68, 67, 69, 72, 73, 73]
```

2026-10-28 68 → 2026-11-30 73（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `8b1e2673d960` · [字段定义](../../DATASET.md)*
