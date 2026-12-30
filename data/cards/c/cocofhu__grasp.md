# cocofhu/grasp

⭐ 359 · Go · MIT · 推送 2026-12-29 · [GitHub](https://github.com/cocofhu/grasp) · 个人维护 · 中文 README

**自托管可视化工作区：统一管理多个项目与并行编码 Agent**

自托管的工作区平台，将编码 Agent、终端、预览与代码集成在同一项目中，任务描述可推进到待评审的 Pull Request。支持两种工作方式：在当前工作区让另一个 Agent 检查未提交改动，或为对比实现创建带独立 Git worktree 的新工作区。任务内可开启 side chats 共享文件与制品、各自持有独立历史与模型配置。架构为 Web 前端 + Go 服务 + Gateway + 沙箱，支持 Docker 单节点、Kubernetes 集群与 E2B 部署。要求 Linux 主机，需要 Git、Docker 与 Docker Compose，MIT 许可。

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

- 一个项目内集成终端、IDE、预览与聊天，仓库可选
- 任务内多工作区：Git worktree 隔离、可复制含未提交改动的沙箱
- Side chats：Agent 可通过 create_session/send_message 等工具协调并行会话
- 提供 Docker、Kubernetes、E2B 三种部署指南与生产清单

## 适用场景

- 并行运行多个编码 Agent 处理不同任务或对比实现
- 团队自托管管理多项目与 Agent 的模型用量
- 让 Agent 在隔离沙箱中协作产出可评审的 PR

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L31: **Grasp** brings coding Agents, terminals, previews and code together in a project. Create a project on the home pa
> L5:  A self-hosted workspace for coding Agents. Work on files together in side chats or try separate branches.
> L87: The web app connects to the Go server over HTTP and WebSocket. The project service manages directories and Git work

## 星数曲线

```mermaid
xychart-beta
    title "cocofhu/grasp 星数(近 7 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-07", "2026-12-09", "2026-12-19", "2026-12-25", "2026-12-30"]
    y-axis "stars" 352 --> 360
    line [353, 354, 356, 357, 358, 359, 359]
```

2026-12-01 353 → 2026-12-30 359（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `fc0c6e755bc6` · [字段定义](../../DATASET.md)*
