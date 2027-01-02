# lufox-digital/skill-repo-skill

⭐ 25 · Shell · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/lufox-digital/skill-repo-skill) · [官网](https://github.com/lufox-digital/skill-repo-skill) · 组织维护

**规范 Agent Skill 仓库布局与发布流程的 Claude Code 技能**

这是一个面向 AI agent 的技能包（Agent Skill），用于标准化技能仓库的目录结构、打包、分发渠道与校验流程：提供标准目录模板、可复用 CI 工作流（validate.yml/release.yml）、拆分许可迁移与 validate-skill.sh 校验脚本。目标用户是维护多个 agent 技能仓库的团队；价值在于沉淀组织特定的仓库约定，校验脚本需 bash 4.3+ 与 Python 3.11+，不含模型调用。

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

- 定义统一的技能仓库目录模板与 plugin.json/composer.json 规范
- 提供 validate-skill.sh 结构校验脚本与可复用 CI 工作流
- 支持 Marketplace、skills 目录、npx、Composer、npm 等 6 种安装方式
- 遵循 Agent Skills 开放标准，兼容多个支持该规范的客户端

## 适用场景

- 从模板引导创建新的技能仓库
- 排查 validate-skill.sh 或打包报错
- 将仓库迁移到 MIT + CC-BY-SA-4.0 拆分许可
- 为技能仓库接入可复用的校验与发布 CI

## 场景标签

 · 领域:AI 生态/开发工具

## 证据(README 行号)

> L13: - **Value categories:** org/project-specific knowledge (Lufox repo shape, split licensing, composer type `ai-agent-
> L19: This is an **Agent Skill** following the open standard originally developed by Anthropic and released for cross-pla
> L28: > Skills are portable packages of procedural knowledge that work across any AI agent supporting the Agent Skills sp

## 星数曲线

```mermaid
xychart-beta
    title "lufox-digital/skill-repo-skill 星数(近 2 点)"
    x-axis ["2026-12-05", "2027-01-02"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-12-05 25 → 2027-01-02 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `1775fd62f7b0` · [字段定义](../../DATASET.md)*
