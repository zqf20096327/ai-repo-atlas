# RunWield/runwield

⭐ 67 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/RunWield/runwield) · [官网](https://www.runwield.dev) · 个人维护

**给 AI 编码代理加人工审批、计划与验证流程的 CLI 工作流工具**

RunWield 是本地运行的工程工作流工具（MIT 开源 CLI/TUI，含 MCP server）：在 AI 代理改动代码前生成计划供用户在浏览器中审批，执行后运行项目 CI 并由独立审查代理逐轮比对 diff 与计划，产出 Work Record 与项目记忆供后续规划复用。请求按六类意图分级，仅高风险工作触发完整流程。可作为 Claude Code / Codex 的插件（Connect），也可独立运行；模型接入使用用户已有的订阅或 API，支持本地 OpenAI 兼容服务器（如 LM Studio）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 计划先审批后执行：Planner 代理写计划，用户在浏览器 UI 批注与批准
- 机械验证 + 多轮语义审查 + git worktree 合并证明作为完成依据
- 请求按六类意图分流，流程开销随风险扩展
- Work Record 与项目记忆以纯 markdown 存于仓库

## 适用场景

- 在 AI 代理改代码前审批计划、约束改动范围
- 为非平凡变更保留决策与验证记录，供后续会话复用
- 在 Claude Code 或 Codex 中接入工程流程门禁
- 用本地模型服务器离线运行工作流

## 场景标签

`工作流自动化` `代码审查` · 领域:效率与自动化

## 证据(README 行号)

> L16: The core is free, runs locally, and it works with any model.
> L98: **RunWield Core** owns local workflow truth. **RunWield Connect** brings those gates into an external agent host.
> L101: Connect keeps the conversation and model calls in Claude Code or Codex. Both plugins use the same MCP server and C

## 星数曲线

```mermaid
xychart-beta
    title "RunWield/runwield 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-26", "2027-01-02"]
    y-axis "stars" 60 --> 68
    line [61, 62, 63, 64, 65, 66, 67, 67]
```

2026-12-04 61 → 2027-01-02 67（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `a7f62b466192` · [字段定义](../../DATASET.md)*
