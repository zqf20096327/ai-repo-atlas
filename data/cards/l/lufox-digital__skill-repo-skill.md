# lufox-digital/skill-repo-skill

⭐ 25 · Shell · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/lufox-digital/skill-repo-skill) · [官网](https://github.com/lufox-digital/skill-repo-skill) · 组织维护

**规范 Agent Skill 仓库结构、分发与校验的 Claude Code 技能**

一个 Claude Code 兼容的 Agent Skill，用于将 Lufox 式技能仓库的目录布局、打包、发布流程与校验标准化：提供 validate-skill.sh 结构校验、可复用 CI 工作流（validate.yml/release.yml）、拆分许可迁移（LICENSE-MIT + LICENSE-CC-BY-SA-4.0）与仓库模板。遵循 Anthropic 发起的开放 Agent Skills 标准，支持 Claude Code、Cursor、GitHub Copilot 等兼容客户端。限制：面向 GitHub 托管、使用拆分许可与 Composer 类型 ai-agent-skill 的仓库；npx 安装方式不包含 hooks/agents/commands 等目录。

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

- validate-skill.sh 校验 SKILL.md、许可证、composer.json、plugin.json 结构
- 6 种安装路径：marketplace、skills 目录克隆、npx、release 下载、Composer、npm
- 提供可复用 CI 工作流与拆分许可迁移脚本
- 扩展（非替代）Anthropic skill-creator，覆盖仓库级约定

## 适用场景

- 为新技能仓库生成标准化目录与配置模板
- 排查 validate-skill.sh 或 marketplace 打包报错
- 将单 LICENSE 仓库迁移到 MIT + CC-BY-SA-4.0 拆分许可
- 让团队仓库接入统一的校验与发布 CI

## 场景标签

 · 领域:AI 开发工具/工程规范

## 证据(README 行号)

> L3: A Claude Code skill for standardizing Lufox skill repository layout, distribution channels, packaging, and validatio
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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `e36fe5457d7c` · [字段定义](../../DATASET.md)*
