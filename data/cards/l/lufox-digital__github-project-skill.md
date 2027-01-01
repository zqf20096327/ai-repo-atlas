# lufox-digital/github-project-skill

⭐ 13 · Shell · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/lufox-digital/github-project-skill) · 组织维护

**给 AI agent 提供 GitHub 仓库配置与管理流程知识的技能包**

遵循 Agent Skills 开放标准的技能包，封装 GitHub 平台专属功能的配置流程：分支保护规则、CODEOWNERS、Issues/Discussions/Projects、子议题层级、Dependabot/Renovate 自动合并、merge queue 与 Rulesets 配置等。附 init-branch-protection.sh、verify-github-project.sh 等脚本，并给出 gh CLI 与 GraphQL API 的操作命令。明确排除 CI/CD 流水线与语言级工具，范围仅限 GitHub 平台功能，面向使用 Claude Code、Cursor、GitHub Copilot 等兼容 agent 的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按 Agent Skills 开放标准打包，可在多种兼容 agent 上加载
- 提供 init-branch-protection.sh 一键设置分支保护基线
- 覆盖子议题层级、merge queue GraphQL 变更、Rulesets 对齐等配置场景
- 含大量触发词清单与排障流程（merge blocked、auto-merge 失败等）

## 适用场景

- 新建 GitHub 仓库时让 agent 完成初始化与分支保护配置
- 排查 PR 无法合并、auto-merge 失效等平台规则冲突
- 将 master 默认分支迁移为 main 并清理旧分支

## 场景标签

 · 领域:开发者工具/GitHub 平台配置

## 证据(README 行号)

> L4: description: "GitHub repository setup and platform-specific features. This skill should be used when creating new Gi
> L19: This is an **Agent Skill** following the open standard originally developed by Anthropic and released for cross-pla
> L27: > Skills are portable packages of procedural knowledge that work across any AI agent supporting the Agent Skills sp

## 星数曲线

```mermaid
xychart-beta
    title "lufox-digital/github-project-skill 星数(近 2 点)"
    x-axis ["2026-12-05", "2027-01-01"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-05 13 → 2027-01-01 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `25614bf6dab5` · [字段定义](../../DATASET.md)*
