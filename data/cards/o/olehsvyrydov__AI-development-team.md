# olehsvyrydov/AI-development-team

⭐ 21 · Python · MIT · 推送 2026-11-19 · [GitHub](https://github.com/olehsvyrydov/AI-development-team) · 个人维护

**编辑器内的 AI 开发团队框架：约48个专职 agent 与带审批门的工作流**

以 Claude Code 插件或通用安装脚本（install.sh）形式分发的可移植 agent 层：包含 43 个 agent skill（15 人核心团队 + 按需专家 + 自动加载的语言技能）、workflow-engine（按变更分级并记录所需门禁）与 versioned workflow.yaml（solo/small-team/regulated 预设）。作为 Claude Code 插件时，在硬性前置门未满足前会机械阻断 git commit/push 与 gh pr create；在其他编辑器中门禁仅为指令。文件式工单 + markdown 知识库为默认，Jira/Confluence 与 MCP 为可选覆盖层。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 15 个核心角色 agent + 按需专家（AI/LLM、MLOps、SRE、移动端等）
- workflow-engine 按 ticket 记录门禁并在未满足处停止
- Claude Code 插件形式可阻断 commit/push/PR 创建
- 通用 install.sh 支持 Claude Code/Cursor/Kiro/VS Code 四种编辑器

## 适用场景

- 给团队的 AI 编码会话加架构/安全评审审批门
- 按变更规模选择 solo/small-team/regulated 工作流强度
- 同一套 agent 技能跨多个项目与编辑器复用

## 场景标签

`编码 Agent` `代码审查` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: > **A reusable AI agent-team framework for your editor.** 43 agent skills (a 15-agent core team + optional specialis
> L11: The framework is a portable agent layer you install once and use across every project. It ships four things:
> L13: - **Agent skills** (`claude/skills/`) — lean `SKILL.md` personas that load deep `references/` on demand; tech stack

## 星数曲线

```mermaid
xychart-beta
    title "olehsvyrydov/AI-development-team 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-10", "2026-12-22", "2026-12-23"]
    y-axis "stars" 17 --> 22
    line [19, 18, 20, 21, 21]
```

2026-11-24 19 → 2026-12-23 21（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `99bf23b0839f` · [字段定义](../../DATASET.md)*
