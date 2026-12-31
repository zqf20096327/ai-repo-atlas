# dimileeh/agent-workspace-fabric

⭐ 13 · Python · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/dimileeh/agent-workspace-fabric) · [官网](https://aira.pro/awf) · 个人维护

**为 AI 编码 agent 提供隔离工作区与 PR 生命周期的控制平面**

AWF 是一个本地控制平面，把 Codex、Claude Code、Cursor 等编码 agent 纳入可复用的工程化流程：每个任务在独立 git worktree 与专属 Docker Compose 栈中运行，按 profile 执行验证阶段，创建 PR 后进入监控循环（处理评审意见、修复 CI、同步基分支、按策略自动合并），结束时清理或保留失败工作区供检查。提供 FastAPI REST API、Typer CLI、MCP 工具与本地操作台。当前为 alpha 状态，仅支持本地单机部署，多节点调度、云托管与多租户授权尚未实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每任务独立 git worktree + Docker Compose 栈隔离，profile 驱动验证
- PR 监控循环：评审意见处理、CI 修复、基分支同步与可选自动合并（默认关闭）
- 提供 REST/CLI/MCP 三种客户端接口与本地操作台
- 供应链防护：对 agent 的依赖安装行为发出警告或阻断

## 适用场景

- 多个编码 agent 并行开发同一代码库时避免状态与端口冲突
- 让 PR 评审意见和 CI 失败由 agent 自动跟进而非人工盯守
- 用统一生命周期管理 Python/Node/Go 等不同技术栈仓库的 agent 任务

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: AWF — one control plane conducting an orchestra of AI coding agents, each in its own isolated workspace, producing m
> L27: AWF is not a chatbot and not a product-planning brain. It is the execution
> L66: 7. Run the selected coding agent inside the workspace container.

## 星数曲线

```mermaid
xychart-beta
    title "dimileeh/agent-workspace-fabric 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-02 13 → 2026-12-31 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `31b315ecac65` · [字段定义](../../DATASET.md)*
