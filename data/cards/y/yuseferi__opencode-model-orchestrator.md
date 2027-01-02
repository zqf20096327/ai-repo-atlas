# yuseferi/opencode-model-orchestrator

⭐ 10 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/yuseferi/opencode-model-orchestrator) · [官网](https://www.npmjs.com/package/opencode-model-orchestrator) · 个人维护

**OpenCode 的成本感知子代理路由插件：主模型规划，便宜模型干活**

一个 OpenCode 插件，把主会话的搜索、小改动、检查类工作路由到四个按层级绑定不同模型的子代理（scout/builder/architect/reviewer），并内置工具守卫（拦截读生成文件、跑全量测试）与循环调用阻断，附 TUI HUD 展示运行状态与节省百分比，以及基于本地 jsonl 日志的节省报告。通过 OpenCode 插件机制安装，零依赖；需 OpenCode V2 插件 API，TUI 部分需 2.4+。README 标注状态为早期（0.x），新会话后自动加载 handoff 尚未实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 四个角色子代理按层级绑定模型，主模型保留规划与升级决策
- 工具守卫拦截生成文件读取、全量测试套件与循环调用
- TUI HUD 显示运行角色、并行次数与节省百分比
- /mo-status 报告按父会话模型定价的子代理成本

## 适用场景

- 降低 OpenCode 编码会话中高频轻量任务的 token 开销
- 在本地与托管模型之间混合搭配各层级模型
- 审计多项目下子代理路由的实际成本变化

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L26: your main model a team of subagents, each pinned to the right model. It routes OpenCode's built-in
> L196: |Roles|Registers `scout`, `builder`, `architect`, `reviewer` as subagents via `ctx.agent.transform`|

## 星数曲线

```mermaid
xychart-beta
    title "yuseferi/opencode-model-orchestrator 星数(近 6 点)"
    x-axis ["2026-12-10", "2026-12-14", "2026-12-16", "2026-12-22", "2026-12-27", "2027-01-02"]
    y-axis "stars" 4 --> 10
    line [5, 6, 7, 8, 9, 9]
```

2026-12-10 5 → 2027-01-02 9（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `233de222dabe` · [字段定义](../../DATASET.md)*
