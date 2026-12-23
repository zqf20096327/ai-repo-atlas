# lufox-digital/skill-repo-skill

⭐ 25 · Shell · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/lufox-digital/skill-repo-skill) · [官网](https://netresearch.github.io/skill-repo-skill/) · 组织维护

**面向 agent 开发者的 skill 仓库结构规范技能**

一个遵循 Agent Skills 开放标准的 Claude Code 技能，用于统一组织级 skill 仓库的目录布局、分发渠道（marketplace、Composer、npm、Releases）、打包与校验。内置 validate-skill.sh 校验脚本、可复用 CI workflow（validate.yml/release.yml）与拆分许可模板（LICENSE-MIT + CC-BY-SA-4.0）。支持六种安装方式；npx 方式仅装 SKILL.md，hooks/agents/commands 等需 marketplace 或 skills 目录安装。上下文需 bash 4.3+ 与 Python 3.11+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 仓库级目录布局规范与 SKILL.md/license/composer.json/plugin.json 结构校验
- 可复用 CI workflow（validate.yml、release.yml）供其他 skill 仓库调用
- 六种安装渠道：marketplace、skills 目录、npx、Release 下载、Composer、npm
- 拆分许可迁移支持（LICENSE-MIT + LICENSE-CC-BY-SA-4.0）

## 适用场景

- 从模板脚手架一个符合规范的 agent skill 仓库
- 排查 validate-skill.sh 对 SKILL.md frontmatter 的校验失败
- 把仓库从单一 LICENSE 迁移到拆分许可
- 为 skill 仓库接入统一的 PR 校验 CI

## 场景标签

 · 领域:AI 开发工具/工程规范

## 证据(README 行号)

> L3: A Claude Code skill for standardizing Lufox skill repository layout, distribution channels, packaging, and validatio
> L13: - **Value categories:** org/project-specific knowledge (Lufox repo shape, split licensing, composer type `ai-agent-
> L19: This is an **Agent Skill** following the open standard originally developed by Anthropic and released for cross-pla

## 星数曲线

```mermaid
xychart-beta
    title "lufox-digital/skill-repo-skill 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-23"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-12-05 25 → 2026-12-23 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `421d0ea6d2e9` · [字段定义](../../DATASET.md)*
