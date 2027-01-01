# santosh79/current

⭐ 10 · Elixir · MIT · 推送 2026-12-10 · [GitHub](https://github.com/santosh79/current) · [官网](https://current-runtime.dev) · 个人维护

**给 Agent 工作流提供提案制运行时：先提案、审批后才执行并留审计日志**

以提案为中心的 Agentic 工作流运行时，用 Elixir/Erlang OTP 编写。模型只产出完整可审查的变更提案（九种类型化 intent），运行时负责解码、验证、记录决策并执行已批准操作；每一步（读取的文件、原始回复、审批、执行结果）写入哈希链事件日志，状态可从日志在另一台机器重放重建。提供 CLI 与 HTTP API，模型输出被视为不可信字节，项目文件不经手模型。当前为单节点本地项目形态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 提案为变更控制单元：模型产出 intent 列表，运行时验证后才执行
- 哈希链事件日志记录请求、读取、审批与执行全过程，可跨机重放
- 读策略限定项目内文件，依赖/构建产物/.git/.env 不暴露给模型
- 支持 CLI review/revise/approve/apply 分步流程与 claims 事后校验

## 适用场景

- 让 AI 修改代码但要求人工审批后才落盘
- 需要回答'这次变更是谁批准的、为什么改'的团队
- 希望 Agent 产出的每一步有可校验的审计记录

## 场景标签

`工作流自动化` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: **A proposal-centric runtime for Agentic workflows**
> L7: A task can originate from a human or another agent. Current coordinates with the model to generate a reviewable prop
> L28: In Current, the model produces a complete, reviewable proposal. A separate runtime validates it, records decisions,

## 星数曲线

```mermaid
xychart-beta
    title "santosh79/current 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-30 10 → 2027-01-01 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `0fbf7349fb13` · [字段定义](../../DATASET.md)*
