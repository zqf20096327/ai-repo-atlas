# nazariitaran/hacopa

⭐ 23 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/nazariitaran/hacopa) · [官网](https://nazariitaran.github.io/hacopa/) · 个人维护

**给开发者与编码 agent 共用的终端项目管理面板**

hacopa 是一个终端 TUI 项目追踪工作区，把工单看板、里程碑、依赖计划图和带行内评论的 Markdown 文档放在同一本地工作区中。agent 通过结构化 CLI（--json 输出、stdin 正文、退出码、etag 冲突保护）读写同一项目状态，人用键盘优先的 TUI 审阅与决策；agent 遇到决策点会把评论标记进 Inbox。数据存于每项目一个 SQLite 库，无账号、无服务器、仓库不留文件；TUI 不轮询，需手动刷新。非 agent 编排器，不生成或调度 agent 运行时。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 工单看板、里程碑、依赖关系图与带锚点评论的文档页
- agent 经结构化 CLI 读写同一项目状态，无需 MCP 服务器
- 内置 skill 自动检测已装编码 agent 并安装（首次启动检测 Claude Code/Codex 等）
- 本地 SQLite 存储、默认离线、仓库目录保持干净

## 适用场景

- 在终端里管理我用编码 agent 开发的项目工单与里程碑
- 对 agent 写的规格文档逐句锚点评论并等待其回复
- 用依赖计划图追踪多工单的执行顺序与阻塞状态
- 在多个 git worktree 并行跑 agent 时共享同一项目数据

## 场景标签

 · 领域:开发者工具/项目管理

## 证据(README 行号)

> L3: Human<>Agent Control Panel — a terminal workspace for you and your coding agents.
> L7: Agents update tickets, docs, and plans through a structured CLI while you read, review, and steer in a keyboard-firs
> L26: - **Oversee the work, not the agents.** hacopa is not an agent orchestrator. It does not spawn or schedule runtimes

## 星数曲线

```mermaid
xychart-beta
    title "nazariitaran/hacopa 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-30", "2027-01-02"]
    y-axis "stars" 21 --> 24
    line [22, 23, 23]
```

2026-12-26 22 → 2027-01-02 23（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `59c5ce010862` · [字段定义](../../DATASET.md)*
