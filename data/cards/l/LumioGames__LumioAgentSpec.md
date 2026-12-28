# LumioGames/LumioAgentSpec

⭐ 18 · JavaScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/LumioGames/LumioAgentSpec) · [官网](https://lumio.games/studio/) · 组织维护 · 中文 README

**统一管理多个 coding agent 的规格驱动项目框架**

把项目管理从各 coding agent 中抽离到仓库内的 `.spec/` 目录：规则、知识、决策记录（ADR）与任务卡集中存放，切换 Claude Code、Codex、Cursor 等客户端时保持同一项目视图。内置六个方法论技能（brainstorming、writing-plans、TDD、调试等）、reviewer 子代理实现写代码者不自审，closeout-gate 与 spec-lint 用机器判定"完成"并拦截提交。Claude Code 获得完整自动化（hooks、会话注入规则、pre-commit 守卫），其他客户端通过 AGENTS.md 入口指针遵循同一流程。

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

- 项目规则与进度存于仓库 `.spec/` 目录，不依赖任何 agent 记忆
- reviewer 子代理强制他审，spec-lint 在提交前机器拦截
- 六个方法论技能 + ADR 决策追加制，规则以 Markdown 文件即注册
- 核心为纯文件与零运行时依赖的 Node 脚本，多客户端共享同一流程

## 适用场景

- 团队在不同 coding agent 间切换而不丢失项目规则与上下文
- 用对抗性审查流程约束 AI 写代码的质量
- 以 ADR 记录设计决策，避免反复解释设计原因

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L39: **It takes project management away from the agent and gives it to one framework. The agent just does the work.**
> L43: 1. **Switch agents freely.** Rules, knowledge, decisions and task progress all live in a `.spec/` directory inside 
> L55: Plainly: **the core is identical everywhere** (rules, knowledge, tasks, the review procedure), because it is just f

## 星数曲线

```mermaid
xychart-beta
    title "LumioGames/LumioAgentSpec 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-13", "2026-12-28"]
    y-axis "stars" 14 --> 19
    line [15, 16, 17, 18, 18]
```

2026-12-04 15 → 2026-12-28 18（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `6d017ab86930` · [字段定义](../../DATASET.md)*
