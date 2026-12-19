# rigour-labs/rigour

⭐ 31 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/rigour-labs/rigour) · [官网](https://www.rigour.run/) · 组织维护

**给编码 Agent 提供团队评审经验简报的代码评审工具**

以 CLI、Git hook、MCP 工具与 GitHub Actions 形式提供的工具：编辑前向 Claude Code/Cursor/Codex 等客户端提供含出处（AGENTS.md、PR 编号）的简报，推送前运行仓库检查，PR 评审给出 findings，评审意见可由人确认后沉淀为团队 lesson，存于自建 PostgreSQL（只存 lessons/decisions 不存代码）。内置检查本地运行无需模型 key，模型评审可选用自选 provider。npm 安装，MIT 许可。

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

- 编辑前简报：规则与历史评审 lesson 均带出处（AGENTS.md、PR #12）
- lesson 晋升需人工确认，不做自动提升
- 团队 lesson 通过自托管 PostgreSQL 共享，不存代码
- 内置检查本地运行无需模型 key，可自选模型评审 provider

## 适用场景

- 让 coding agent 编辑前了解团队此前的评审约定
- push 前运行仓库检查拦截问题
- 在 GitHub Actions 中自动评审每个 PR
- 团队跨克隆共享经人工确认的评审 lesson

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: **Rigour briefs your coding agent before it edits, using your team's own review history.**
> L17: Works with Claude Code, Cursor and Codex: Claude Code is briefed automatically before each file's first edit; Curso

## 星数曲线

```mermaid
xychart-beta
    title "rigour-labs/rigour 星数(近 3 点)"
    x-axis ["2026-11-16", "2026-12-10", "2026-12-19"]
    y-axis "stars" 28 --> 32
    line [29, 31, 31]
```

2026-11-16 29 → 2026-12-19 31（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e4739293ee84` · [字段定义](../../DATASET.md)*
