# lufox-digital/skill-repo-skill

⭐ 25 · Shell · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/lufox-digital/skill-repo-skill) · [官网](https://netresearch.github.io/skill-repo-skill/) · 组织维护

**指导 Lufox 风格技能仓库结构化与分发规范的 Agent Skill**

一个 Claude Code 兼容的 Agent Skill，用于统一技能仓库的目录布局、打包、分发渠道（marketplace/Composer/npm/releases）、拆分许可与校验。以 Anthropic 风格单文件 skill 为基础扩展出仓库级约定，提供 validate-skill.sh 结构校验脚本、可复用 CI 工作流（validate.yml/release.yml）与 eval 用例。面向需要创建或迁移 Lufox 风格技能仓库的团队；运行校验脚本需 Bash 4.3+ 与 Python 3.11+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 定义标准技能仓库布局并提供 validate-skill.sh 结构校验
- 提供可复用 CI 工作流（validate.yml、release.yml）供其他仓库调用
- 支持 marketplace、skills 目录、npx、release、Composer、npm 六种安装途径
- LICENSE-MIT + LICENSE-CC-BY-SA-4.0 拆分许可迁移支持

## 适用场景

- 为新技能仓库生成标准目录与 manifest 模板
- 排查 validate-skill.sh 或打包校验失败的原因
- 将单 LICENSE 仓库迁移为 MIT/CC-BY-SA 拆分许可
- 在 PR 中接入可复用校验与发布工作流

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: A Claude Code skill for standardizing Lufox skill repository layout, distribution channels, packaging, and validatio
> L19: This is an **Agent Skill** following the open standard originally developed by Anthropic and released for cross-pla
> L28: > Skills are portable packages of procedural knowledge that work across any AI agent supporting the Agent Skills sp

## 星数曲线

```mermaid
xychart-beta
    title "lufox-digital/skill-repo-skill 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-27"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-12-05 25 → 2026-12-27 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `b2b30d283e20` · [字段定义](../../DATASET.md)*
