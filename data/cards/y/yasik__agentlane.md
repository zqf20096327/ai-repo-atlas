# yasik/agentlane

⭐ 10 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/yasik/agentlane) · [官网](https://getagentlane.dev) · 个人维护

**给 AI agent 提供持久身份、收件箱与状态的运行时框架**

面向构建多 agent 系统的 Python 运行时与 harness：每个 agent 拥有稳定地址、收件箱与可跨进程延续的状态文件，模型、harness、进程与机器均可替换而 agent 身份不变。agent 用 Markdown 文件定义（frontmatter 为配置、正文为系统提示），支持 subagents 委派、分布式 runtime、addressed 消息与 pub/sub，并可把 Claude Agent SDK 等 harness 绑定为可寻址的 Task。采用 MIT 许可，要求 Python 3.12，提供 npm 包供 TypeScript 应用桥接。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 以 Markdown 文件定义，状态可跨进程持久化并可恢复
- addressed 消息与 pub/sub 通信，支持从单进程扩展到分布式 worker
- 可接入 Claude Agent SDK 等 harness 作为可寻址 Task
- 分层架构：Runtime/Messaging/Models/Harness/Transport/Tracing 可单独选用

## 适用场景

- 构建需要长期运行、可人工审核的多 agent 系统
- 让多个专用 agent 通过消息互相委派任务
- 把单机 agent 迁移到分布式 worker 池而不改通信方式

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L72: Most agent frameworks start with a prompt, a few tools, and a loop. AgentLane
> L213: |Runtime|agent identity, execution, scheduling, local and distributed workers|Engine and Execution · Distributed R

## 星数曲线

```mermaid
xychart-beta
    title "yasik/agentlane 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-11"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-04 10 → 2026-12-11 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `812b24663cf3` · [字段定义](../../DATASET.md)*
