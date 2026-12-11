# lufox-digital/skill-repo-skill

⭐ 25 · Shell · NOASSERTION · 推送 2026-12-09 · [GitHub](https://github.com/lufox-digital/skill-repo-skill) · [官网](https://netresearch.github.io/skill-repo-skill/) · 组织维护

**给 agent 的技能仓库结构规范：统一布局、分发与校验**

以 Agent Skill 形式封装的组织级规范，定义 Lufox 风格技能仓库的标准目录布局、plugin.json/composer.json 结构、拆分许可（MIT + CC-BY-SA-4.0）与发布流程，附带 validate-skill.sh 校验脚本和可复用 CI 工作流。面向维护多个技能仓库的团队，解决布局、打包与 CI 漂移问题。通过 marketplace、skills 目录、npx、release 下载、Composer、npm 六种方式安装；校验脚本需 bash 4.3+ 与 Python 3.11+。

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

- 一套标准技能仓库布局与模板，含 plugin.json 与 composer type ai-agent-skill
- validate-skill.sh 结构校验（SKILL.md、许可证、manifest），不调用模型
- 可复用 CI 工作流（validate.yml、release.yml）供其他仓库接入
- 六种安装渠道：marketplace、skills 目录、npx、release、Composer、npm

## 适用场景

- 新建或规范化团队的 agent skill 仓库布局
- 接入统一的校验与发布 CI 流程
- 把单 LICENSE 仓库迁移到 MIT + CC-BY-SA 拆分许可

## 场景标签

 · 领域:AI 生态/工程规范

## 证据(README 行号)

> L7: Lufox maintains many agent skills; without a shared layout, packaging and CI drift across repositories. This skill d
> L19: This is an **Agent Skill** following the open standard originally developed by Anthropic and released for cross-pla
> L28: > Skills are portable packages of procedural knowledge that work across any AI agent supporting the Agent Skills sp

## 星数曲线

```mermaid
xychart-beta
    title "lufox-digital/skill-repo-skill 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-11"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-12-05 25 → 2026-12-11 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `4faeebbc8a0a` · [字段定义](../../DATASET.md)*
