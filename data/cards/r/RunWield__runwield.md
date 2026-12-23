# RunWield/runwield

⭐ 66 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/RunWield/runwield) · [官网](https://www.runwield.dev) · 组织维护

**给开发者的 AI 代码变更工作流：先批计划再执行并验证**

面向开发者与工程团队的 CLI/TUI 工具，围绕 Plan 生命周期组织 AI 编码流程：Planner 生成计划供人在浏览器中审批，Engineer 在隔离 git worktree 中执行，随后运行项目 CI 并由独立 Reviewer 多轮比对 diff 与计划，交付由 Git 提交确认。产物（Plan/PRD/ADR/Work Record）以 markdown 存于仓库。核心免费、本地运行，MIT 开源；可通过 Claude Code 插件使用，也可独立安装并接入 API 供应商或本地 OpenAI 兼容服务器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 计划审批后才允许改动代码，独立 Reviewer 多轮语义审查
- CI 机械验证与 Git 确认提交落地后才标记 verified
- 每次计划产出 Work Record 与可搜索项目记忆
- 支持 Claude Code 插件与独立安装，可接本地 OpenAI 兼容服务器（如 LM Studio）

## 适用场景

- AI 改代码前先审批计划，避免大 diff 后返工
- 要求变更经过验证并有记录后才合并
- 沉淀团队项目决策与经验供后续规划复用

## 场景标签

`编码 Agent` `代码审查` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L13: they were building. RunWield fixes that. It's a senior tech lead in a box: it reads your repo, writes a plan you ap
> L87: **RunWield Core** owns local workflow truth. **RunWield Connect** brings those gates into an external agent host.
> L155: **3. "Done" is proven, not asserted.** This is the part most harnesses skip. When an Engineer says it's finished,

## 星数曲线

```mermaid
xychart-beta
    title "RunWield/runwield 星数(近 8 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-07", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-23"]
    y-axis "stars" 59 --> 67
    line [60, 61, 62, 63, 64, 65, 66, 66]
```

2026-11-24 60 → 2026-12-23 66（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `29f30a64928b` · [字段定义](../../DATASET.md)*
