# lufox-digital/git-workflow-skill

⭐ 66 · Shell · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/lufox-digital/git-workflow-skill) · 组织维护

**为 AI Agent 提供工作流最佳实践的开源技能包**

一个遵循 Agent Skills 开放标准的过程性知识技能包，内容覆盖分支策略（Git Flow/GitHub Flow/主干开发）、Conventional Commits 提交规范、PR 协作流程、CI/CD 集成与 Git hooks 等。兼容 Claude Code、Cursor、GitHub Copilot 等支持该标准的 Agent。提供 marketplace、skills 目录克隆、npx skills、Composer、npm 多种安装途径；npx 方式仅安装 SKILL.md，hooks 与 commands 需经 marketplace 或 skills 目录加载。README 末尾声明采用 split licensing。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 遵循 Anthropic 发起的 Agent Skills 开放标准，跨平台可移植
- 覆盖分支策略、Conventional Commits、PR 流程、CI/CD、Git hooks 等领域
- 提供 /pr-finish 命令驱动 PR 到合并状态（preflight/rebase/修 CI/合并）
- 支持 marketplace、skills 目录、npx、Composer、npm 多种安装方式

## 适用场景

- 让 Claude Code 等 Agent 按 Git Flow 或主干开发规范搭建团队分支流程
- 为项目配置 Conventional Commits 与语义化版本发布
- 通过 Agent 配置 PR 工作流、分支保护与 pre-commit hooks
- 用 /pr-finish 命令让 Agent 完成 rebase、CI 修复与 PR 合并

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: This is an **Agent Skill** following the open standard originally developed by Anthropic and released for cross-plat
> L15: > Skills are portable packages of procedural knowledge that work across any AI agent supporting the Agent Skills sp
> L19: - **Branching Strategies**: Git Flow (feature/release/hotfix branches), GitHub Flow (simple feature branches), trun

## 星数曲线

```mermaid
xychart-beta
    title "lufox-digital/git-workflow-skill 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-08"]
    y-axis "stars" 65 --> 67
    line [66, 66]
```

2026-12-05 66 → 2026-12-08 66（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `1e901f370afc` · [字段定义](../../DATASET.md)*
