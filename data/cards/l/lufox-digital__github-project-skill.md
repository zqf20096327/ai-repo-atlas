# lufox-digital/github-project-skill

⭐ 13 · Shell · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/lufox-digital/github-project-skill) · 组织维护

**给 AI agent 用的 GitHub 仓库配置与平台功能技能包**

遵循 Agent Skills 开放标准的技能包，向兼容的 AI agent 提供GitHub 平台配置的程序性知识：分支保护、CODEOWNERS、Issues/Discussions/Projects、子议题层级、Dependabot/Renovate 自动合并、merge queue 与 GraphQL enqueuePullRequest、master→main 分支迁移等。内置初始化与校验脚本，通过 Claude Code 插件市场、skills 目录、npx、Composer、npm 等多种途径安装；范围限定 GitHub 平台功能，不覆盖 CI/CD 与语言工具链。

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

- 遵循 Agent Skills 开放标准，支持 Claude Code/Cursor/GitHub Copilot 等兼容平台
- 提供 init-branch-protection.sh 初始化与 verify-github-project.sh 校验脚本
- 覆盖分支保护、规则集冲突诊断、merge queue 与 PR 评审线程的程序化解决
- 多种安装途径：插件市场、skills 目录 git clone、npx、Composer、npm

## 适用场景

- 新建 GitHub 仓库时让 agent 一键配置分支保护与仓库设置
- 排查 PR 无法合并、auto-merge 失效、规则集合并方式冲突
- 把 master 默认分支迁移为 main 并清理旧分支
- 为 Dependabot/Renovate 依赖 PR 配置自动合并流程

## 场景标签

 · 领域:开发工具/DevOps 自动化

## 证据(README 行号)

> L19: This is an **Agent Skill** following the open standard originally developed by Anthropic and released for cross-pla
> L27: > Skills are portable packages of procedural knowledge that work across any AI agent supporting the Agent Skills sp
> L4: description: "GitHub repository setup and platform-specific features. This skill should be used when creating new Gi

## 星数曲线

```mermaid
xychart-beta
    title "lufox-digital/github-project-skill 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-10"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-05 13 → 2026-12-10 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `dc834f4d79d3` · [字段定义](../../DATASET.md)*
