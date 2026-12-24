# RunWield/runwield

⭐ 66 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/RunWield/runwield) · [官网](https://www.runwield.dev) · 个人维护

**给开发者的 AI 编码工作流控制层：先审批计划再改代码**

RunWield 是一个本地运行的软件工程工作流工具：读取仓库后由 Planner 生成计划供用户在浏览器中审批，再由专项 agent 在隔离 git worktree 中执行，完成后须经 CI 机械验证与独立 Reviewer 多轮语义审查，并通过 Git 确认提交到达记录分支才标记 verified。请求按六种意图分流，只有高风险工作走完整计划流程。每个已完成的计划产出 Work Record，与项目记忆、PRD、ADR 一起作为持久知识层，以纯 markdown 存于仓库。核心 MIT 开源，v0.16 需一次性导入旧 Plan Store 数据。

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

- 计划先审后执行：Planner 写计划、用户浏览器内批注审批、批准前不动代码
- 完成即证明：项目真实 CI + 独立 Reviewer 多轮审查 + Git 验证落地分支
- 六种意图分流，ceremony 随风险伸缩（Inquiry/Quick fix/Planned Change/Project 等）
- Work Record、PRD、ADR 以纯 markdown 存仓库，可 grep/diff/版本管理

## 适用场景

- 让 agent 改代码前先约定计划，避免事后逆向理解大 diff
- 团队希望每次变更留下决策与验证记录，供后续规划复用
- 小改动保持快速、高风险变更自动升级为完整计划流程

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L13: they were building. RunWield fixes that. It's a senior tech lead in a box: it reads your repo, writes a plan you ap
> L36: Claude Code, Codex, Pi, and OpenCode are general-purpose coding tools. RunWield is a specialized engineering workfl
> L87: **RunWield Core** owns local workflow truth. **RunWield Connect** brings those gates into an external agent host.

## 星数曲线

```mermaid
xychart-beta
    title "RunWield/runwield 星数(近 8 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-07", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-24"]
    y-axis "stars" 59 --> 67
    line [60, 61, 62, 63, 64, 65, 66, 66]
```

2026-11-25 60 → 2026-12-24 66（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `c0666d09b70e` · [字段定义](../../DATASET.md)*
