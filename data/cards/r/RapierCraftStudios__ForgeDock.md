# RapierCraftStudios/ForgeDock

⭐ 116 · JavaScript · AGPL-3.0 · 推送 2026-12-08 · [GitHub](https://github.com/RapierCraftStudios/ForgeDock) · [官网](https://rapiercraftstudios.github.io/ForgeDock/) · 组织维护

**面向开发团队的 GitHub issue 自动转 PR 的 AI 编码流水线**

ForgeDock 把 GitHub issue 交给编码 agent 处理并产出可合并的 PR，每条 issue 一条 lane，可并行编排；构建-检查-评审-合并四阶段由引擎而非模型决策，脚本做确定性检查，模型只做判断。所有状态、决策与遥测以结构化评论和标签记录在 GitHub 上，可用 forgedock audit 只读审计任意仓库的 agent 行为，报告自我生成比率 m 与成本指标。运行依赖 Claude Code 订阅或 API key、GitHub CLI 与 Node.js ≥ 18。核心为 AGPL-3.0，商业许可另行提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- issue 进、PR 出的多 lane 并行流水线，状态以 GitHub 为唯一记录
- forgedock audit 只读审计任意仓库：自我生成比率 m、issue 来源、AI 评审足迹
- 确定性检查先于模型判断执行，PR 自身 diff 的缺陷在同 PR 内修复
- orchestrate 按 issue 的 Depends-on 依赖调度 lane 并可在重启后恢复

## 适用场景

- 把积压的 GitHub issue 批量交给 agent 处理到合并
- 审计团队/agent 在仓库上产生的实际工作与成本
- 用流水线自身的遥测监控 agent 是否在自造工作量

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L9:  ForgeDock turns GitHub issues into merged pull requests with AI coding agents, one issue per lane, many lanes in pa
> L87: **Needs:** Claude Code (subscription or `ANTHROPIC_API_KEY`) · GitHub CLI, authenticated · Node.js ≥ 18.
> L125: |Runtime|Built for Claude Code (CLI or subscription). OpenCode is supported with documented parity limits. Other a

## 星数曲线

```mermaid
xychart-beta
    title "RapierCraftStudios/ForgeDock 星数(近 6 点)"
    x-axis ["2026-11-08", "2026-11-20", "2026-11-23", "2026-11-27", "2026-12-04", "2026-12-08"]
    y-axis "stars" 115 --> 120
    line [119, 117, 118, 117, 116, 116]
```

2026-11-08 119 → 2026-12-08 116（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `8f08984bd259` · [字段定义](../../DATASET.md)*
