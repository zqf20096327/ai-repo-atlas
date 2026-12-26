# doordash-oss/agentic-orchestrator

⭐ 147 · Go · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/doordash-oss/agentic-orchestrator) · 组织维护

**桌面应用：编排编码 agent 完成整个功能开发直至 PR**

DoorDash 开源的桌面应用，将目标转为一次有监督的运行：调用用户已有的编码 agent（Claude Code、Codex、OpenCode）按 Inquire→Research→Look→Design→Plan→Build→Review→Publish 八个阶段推进，途中向用户提问、给出备选方案并最终发布 pull request。各步骤以书面文档衔接而非依赖对话记忆，审查在独立会话中进行，每个功能使用独立分支与 worktree，可并行多个功能并在用量限制恢复后续跑。面向希望以决策点介入、以 PR 收尾的开发者，支持 macOS 与 Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 八阶段功能开发流程，用户在关键节点决策
- 每步从书面文档启动，可阅读、编辑或回退到早前步骤
- 审查 agent 运行在独立会话，各步骤可使用不同模型
- 每个功能独立分支与 worktree，可并行运行

## 适用场景

- 让编码 agent 完整实现一个功能并产出 PR
- 在关键设计/计划节点人工介入审批或反驳
- 并行推进多个互不冲突的功能分支

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Agentic Orchestrator (Agentico for short) is a desktop app that runs your coding agents through a whole feature. The
> L7: It uses the agents you already have: Claude Code, Codex or OpenCode.
> L32: You also need `git`, the GitHub CLI and at least one of the three agents, all signed in. The install guide has the 

## 星数曲线

```mermaid
xychart-beta
    title "doordash-oss/agentic-orchestrator 星数(近 14 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 133 --> 148
    line [134, 135, 136, 138, 139, 140, 141, 142, 143, 144, 145, 146, 147, 147]
```

2026-11-27 134 → 2026-12-26 147（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `062646f79934` · [字段定义](../../DATASET.md)*
