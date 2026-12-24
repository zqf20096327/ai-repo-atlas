# digitaldrywood/detent

⭐ 20 · Go · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/digitaldrywood/detent) · [官网](https://digitaldrywood.com) · 组织维护

**看板驱动的编码 Agent 工作编排工具**

以单个 Go 二进制交付的看板驱动 Agent 编排系统：Hub 持有看板、议题、会话历史与策略，Runner 在用户自控机器上为每个就绪议题创建隔离 Git worktree，启动 Codex 或 Claude Code 执行，经过自定义 gate 校验与人工审查后串行落地合并。面向希望让编码 Agent 按既定流程批量处理工程议题的团队。提供 Detent Cloud 与自托管两种模式，Hub 通过 MCP 对外暴露看板与议题操作接口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个议题在隔离 Git worktree 中由编码 Agent 处理
- gate 命令与人工审查两道闸门决定变更推进
- 合并串行化，一次落地一个变更
- Runner 不存模型凭据，复用机器上已有 Agent 登录

## 适用场景

- 把 GitHub Projects 看板上的议题自动分派给编码 Agent 完成
- 在自建服务器上编排多个并行 Agent 工作流并控制合并节奏
- 为团队设置人工审查关口后再允许 Agent 变更落地

## 场景标签

`工作流自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L8: Detent runs your engineering process with coding agents. You write issues on a board; Detent hands each ready issue 
> L61: 1. **You put an issue in `Todo`.** A runner that holds the project claims it, creates an isolated worktree, and sta
> L108: The Hub exposes its board, issues, changes, runners, and settings over MCP, so your own agent can file issues, rea

## 星数曲线

```mermaid
xychart-beta
    title "digitaldrywood/detent 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-24"]
    y-axis "stars" 15 --> 21
    line [16, 20, 20]
```

2026-11-25 16 → 2026-12-24 20（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `d7294d3fdf04` · [字段定义](../../DATASET.md)*
