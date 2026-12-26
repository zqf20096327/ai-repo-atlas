# cocofhu/grasp

⭐ 359 · Go · MIT · 推送 2026-12-25 · [GitHub](https://github.com/cocofhu/grasp) · 个人维护 · 中文 README

**自托管工作区：统一管理多个项目与并行编码 Agent**

Grasp 将编码 Agent、终端、预览与代码整合在一个项目工作区内，用户从任务描述出发，经 Agent 工作产出可供审查的 pull request。项目可脱离 Git 仓库创建，每个任务运行在独立沙箱目录，支持 Git worktree 分支隔离与并行审查；Agent 间通过 workspace_create 与 agent_handoff 两种 MCP 授权完成工作交接。Web 与 Go 服务端经 HTTP/WebSocket 通信，Runner 分配沙箱，支持 Docker/Kubernetes/E2B 部署，需 Linux 主机与 Docker Compose。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在一个可视化工作流中管理多项目与并行编码 Agent，产出可审查的 PR
- 任务级沙箱隔离，支持 Git worktree 分支与 Isolated 并行审查
- Agent 间 handoff 交接机制，MCP 双授权（workspace_create/agent_handoff），聊天记录与结果不自动转发
- 支持 Docker、Kubernetes、E2B 三种部署方式，提供消息/用量追踪与断线恢复回执

## 适用场景

- 同时运行多个编码 Agent 处理不同项目任务
- 让两个 Agent 分别实现方案并对比代码
- 团队自托管环境里审查并合并 Agent 产生的分支
- 管理 Agent 会话的模型、工具与用量

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  A self-hosted workspace for coding Agents. Share changes, branch when needed and authorize Agents to hand off work.
> L31: **Grasp** brings coding Agents, terminals, previews and code together in a project. Create a project on the home pa
> L44: Requirements: a **Linux** host with Git, Docker and Docker Compose (services use host networking).

## 星数曲线

```mermaid
xychart-beta
    title "cocofhu/grasp 星数(近 8 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-02", "2026-12-07", "2026-12-09", "2026-12-19", "2026-12-25", "2026-12-26"]
    y-axis "stars" 352 --> 369
    line [368, 353, 354, 356, 357, 358, 359, 359]
```

2026-11-27 368 → 2026-12-26 359（-9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `fe8fec56c0ab` · [字段定义](../../DATASET.md)*
