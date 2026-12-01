# BaseInfinity/claude-sdlc-harness

⭐ 53 · Shell · 推送 2026-11-17 · [GitHub](https://github.com/BaseInfinity/claude-sdlc-harness) · [官网](https://www.npmjs.com/package/agentic-sdlc-wizard) · 个人维护

**给 Claude Code 加装 SDLC 纪律的钩子/技能工具包**

面向 AI 编码 agent 的软件开发生命周期执行系统：通过安装时自动检测技术栈，生成定制的 CLAUDE.md、SDLC.md、TESTING.md、ARCHITECTURE.md 以及 hooks 与 skills，强制 Claude 编码前先规划、交付前先写测试（TDD）、置信度低时上报。内置 CI 合规评分（0-10）、A/B 基线对比、CUSUM 漂移检测等度量机制，以及周/月度自改进工作流。提供 npm、brew、curl、GitHub CLI、Claude 插件等多种安装方式。已知缺陷：全新项目上自动调用不生效，需手动运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动检测技术栈并生成定制 hooks + skills + 文档
- CI 中对每个 PR 做 SDLC 合规评分（0-10 分）
- 跨模型评审机制：要求用不同厂商模型检查 Claude 的产出
- CUSUM 漂移检测与 95% 置信区间 A/B 基线对比

## 适用场景

- 让 Claude Code 团队自动执行 TDD 与计划先行的流程
- 在 CI 中检测 AI 编码产出的流程合规性回归
- 高风险变更用另一家模型的 CLI 做交叉评审

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: A **self-evolving Software Development Life Cycle (SDLC) enforcement system for AI coding agents**. Makes Claude pla
> L11: > **Built for Claude Code.** Using OpenAI's Codex CLI instead? Check out `codex-sdlc-wizard`. Need privacy-first / 
> L30: **Requires Claude Code** (Anthropic's CLI for Claude). Install it with the native installer — `curl -fsSL https://c

## 星数曲线

```mermaid
xychart-beta
    title "BaseInfinity/claude-sdlc-harness 星数(近 6 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-06", "2026-11-08", "2026-12-01"]
    y-axis "stars" 50 --> 54
    line [51, 52, 53, 51, 53, 53]
```

2026-10-29 51 → 2026-12-01 53（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `c787f4875286` · [字段定义](../../DATASET.md)*
