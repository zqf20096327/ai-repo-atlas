# RunWield/runwield

⭐ 61 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/RunWield/runwield) · [官网](https://www.runwield.dev) · 个人维护

**AI 编码工作流控制层：先审计划再动代码**

面向开发者的编码 agent 工作流工具：读取仓库后由 Planner agent 生成计划，用户在浏览器 UI 中批注、修改并批准后才允许改代码；请求按六类意图分流，只有高风险工作才进入计划流程。执行在隔离 git worktree 中进行，完成后需通过 CI、多轮独立审查，并由 Git 确认提交落在记录分支才算完成。每次变更生成 Work Record 与项目记忆，工件以纯 markdown 存于仓库。核心免费本地运行，提供 CLI+TUI、ACP 服务器与 Claude Code/Codex 插件适配。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 计划先行：Planner 生成计划，浏览器内批注/批准后才执行
- 六类意图分流，流程开销随风险伸缩
- 完成证明：CI 验证、独立审查轮次、Git 确认合并
- Work Record 与项目记忆以纯 markdown 存于仓库

## 适用场景

- 让 AI agent 改代码前先审查并批准其计划
- 对高风险变更要求通过 CI 与独立审查后才能落地
- 让团队的项目决策沉淀为可检索的工作记录

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L9: they were building. RunWield fixes that. It's a senior tech lead in a box: it reads your repo, writes a plan you app
> L66: **RunWield Core** owns local workflow truth. **RunWield Connect** brings those gates into an external agent host.
> L202: RunWield is built on Pi and ships as a single compiled binary.

## 星数曲线

```mermaid
xychart-beta
    title "RunWield/runwield 星数(近 8 点)"
    x-axis ["2026-10-29", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-21", "2026-11-22", "2026-11-26", "2026-12-01"]
    y-axis "stars" 50 --> 62
    line [54, 51, 56, 57, 59, 60, 61, 61]
```

2026-10-29 54 → 2026-12-01 61（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `32399686afb7` · [字段定义](../../DATASET.md)*
