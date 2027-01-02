# cocofhu/grasp

⭐ 358 · Go · MIT · 推送 2027-01-01 · [GitHub](https://github.com/cocofhu/grasp) · 个人维护

**自托管工作区：管理多个项目与并行 coding agents**

Grasp 将 coding Agent、终端、预览和代码整合在同一项目中：从任务描述出发，最终产出可供评审的 pull request。项目共享一个沙箱，任务内可创建多个工作区（Git worktree），支持主聊天与侧聊并行协作，Agent 可通过工具协调侧聊。运行需 Linux 主机及 Git、Docker、Docker Compose，通过 start.sh 启动包含 PostgreSQL、MinIO/外部 S3、Redis、Gateway 的服务栈，支持单节点与集群、Kubernetes 与 E2B 部署。Agent 与模型需自行配置工具凭据和模型 API 账户。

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

- 任务从描述到 pull request 的完整工作流
- 主聊天与侧聊并行，共享文件与 artifacts，各具独立历史与模型
- 每个任务可复制独立 workspace（含未提交改动）
- 支持 Docker、Kubernetes 与 E2B 沙箱部署

## 适用场景

- 同时运行多个 coding agent 并行处理不同任务
- 在可视化界面中比较不同实现方案
- 自托管管理团队 coding agent 的沙箱与凭据

## 场景标签

`编码 Agent` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  A self-hosted workspace for coding Agents. Work on files together in side chats or try separate branches.
> L31: **Grasp** brings coding Agents, terminals, previews and code together in a project. Create a project on the home pa
> L46: Requirements: a **Linux** host with Git, Docker and Docker Compose (services use host networking).

## 星数曲线

```mermaid
xychart-beta
    title "cocofhu/grasp 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-09", "2026-12-19", "2026-12-25", "2027-01-02"]
    y-axis "stars" 353 --> 360
    line [354, 356, 357, 358, 359, 359]
```

2026-12-04 354 → 2027-01-02 359（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `60ea7e67bace` · [字段定义](../../DATASET.md)*
