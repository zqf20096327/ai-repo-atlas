# RunWield/runwield

⭐ 65 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/RunWield/runwield) · [官网](https://www.runwield.dev) · 个人维护

**给 AI 编码代理加计划审批与验证门的工作流工具**

RunWield 是一个面向工程团队的 AI 编码工作流工具（CLI/TUI/本地 Workspace/ACP 服务器，MIT 开源）：在代理改代码前先生成计划供人工审批，由专职角色代理（Planner/Engineer/Reviewer）执行，用真实 CI 与多轮语义评审验证 diff 是否符合计划，经 Git 确认落地后生成 Work Record 与 QA 清单。请求按六种意图分流，风险高的才走完整流程。核心本地运行，支持任意模型（含 LM Studio 等本地 OpenAI 兼容服务）。可作为 Claude Code 插件或独立运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 计划审批前置：实现前先在浏览器 UI 中评审、修订并批准 Plan
- 完成证明机制：CI 机械验证 + 多轮收敛式 diff 对计划评审 + Git 落地确认
- 六类意图分流，按风险调整流程开销
- Work Record、PRD、ADR 以纯 markdown 存于仓库，可 grep/diff/版本化

## 适用场景

- 让 AI 代理改代码前先确认实施方案，避免事后重读 40 文件 diff
- 团队希望留存每次变更的决策与验证记录供后续规划复用
- 在 Claude Code/Codex 中以插件形式引入计划与验证门

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L9: they were building. RunWield fixes that. It's a senior tech lead in a box: it reads your repo, writes a plan you app
> L63: Choose a supported subscription or API provider on first run, or connect a local OpenAI-compatible server such as
> L83: **RunWield Core** owns local workflow truth. **RunWield Connect** brings those gates into an external agent host.

## 星数曲线

```mermaid
xychart-beta
    title "RunWield/runwield 星数(近 9 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-26", "2026-12-07", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 56 --> 66
    line [57, 59, 60, 61, 62, 63, 64, 65, 65]
```

2026-11-20 57 → 2026-12-19 65（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `2a8b952ebfea` · [字段定义](../../DATASET.md)*
