# lufox-digital/skill-repo-skill

⭐ 25 · Shell · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/lufox-digital/skill-repo-skill) · [官网](https://netresearch.github.io/skill-repo-skill/) · 组织维护

**规范 agent skill 仓库结构的多渠道分发指南技能**

一个遵循 Agent Skills 开放标准的 Claude Code 技能，用于将 Lufox 风格的技能仓库结构标准化：定义统一目录布局、plugin.json/composer.json 清单约定、拆分许可（MIT + CC-BY-SA-4.0）、可复用 CI 工作流与 validate-skill.sh 校验脚本，支持经 marketplace、npm、Composer、skills 目录等多渠道分发。它扩展而非替代 Anthropic 的 skill-creator（后者聚焦单文件 SKILL.md）。运行校验脚本需 bash 4.3+ 与 python3 3.11+；npx 安装方式会丢弃 hooks/agents/commands 等内容。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 标准仓库布局模板与 SKILL.md/许可/清单结构校验脚本
- 六种安装/分发途径：marketplace、skills 目录、npx、release 下载、Composer、npm
- 可复用 CI 工作流（validate.yml、release.yml）供其他技能仓库调用
- 测试套件不调用模型，使用 stub claude 运行

## 适用场景

- 从模板搭建一个新的 Lufox 风格技能仓库
- 排查 validate-skill.sh 对 SKILL.md frontmatter 的报错
- 将仓库从单一 LICENSE 迁移到 MIT+CC-BY-SA-4.0 拆分许可
- 为技能仓库接入可复用的校验与发布 CI

## 场景标签

 · 领域:AI 开发工具/工程规范

## 证据(README 行号)

> L3: A Claude Code skill for standardizing Lufox skill repository layout, distribution channels, packaging, and validatio
> L19: This is an **Agent Skill** following the open standard originally developed by Anthropic and released for cross-pla
> L32: - Creating or bootstrapping a **Lufox-style skill repository**

## 星数曲线

```mermaid
xychart-beta
    title "lufox-digital/skill-repo-skill 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-26"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-12-05 25 → 2026-12-26 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `df2d1ddd0128` · [字段定义](../../DATASET.md)*
