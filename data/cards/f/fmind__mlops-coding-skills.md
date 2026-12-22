# fmind/mlops-coding-skills

⭐ 24 · MIT · 推送 2026-12-19 · [GitHub](https://github.com/fmind/mlops-coding-skills) · [官网](https://mlops-coding-course.fmind.dev/) · 个人维护

**MLOps 编码课程的 Agent 技能集，供 AI 编码助手加载**

配套 MLOps Coding Course 的 Agent Skills 集合：每个技能对应课程一章，以 SKILL.md（YAML frontmatter + Markdown 指令）形式提供项目初始化、原型、包化、验证、CI/CD、协作与可观测性等环节的方法论指导。技能遵循开放 SKILL.md 标准，通过符号链接放入 .agents/skills/ 后可被 Antigravity、Gemini CLI、Claude Code、GitHub Copilot 等助手发现加载。维护端使用 mise 工具链与 dprint/actionlint/gitleaks/trivy 等检查。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7 个技能对应课程 7 章，覆盖原型到生产流程
- 遵循开放 SKILL.md 标准，多数 agent 可从约定路径发现
- 通过 symlink 或 gemini skills install 安装
- 贡献流程含格式化、lint、密钥扫描与 Agent Skills 规范校验

## 适用场景

- 让 AI 编码助手按 MLOps 课程规范指导项目搭建
- 在团队项目中统一 AI 助手的工程最佳实践指令
- 学习 MLOps 课程时配合助手逐步实践各章内容

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L5: This project contains a collection of **Agent Skills** designed to accompany the MLOps Coding Course. These skills a
> L9: Agent Skills are specialized context or instructions that you can load into your AI assistant. Each skill is a folde
> L27: Skills follow the open `SKILL.md` standard, so most agents discover them from a well-known folder. The workspace-st

## 星数曲线

```mermaid
xychart-beta
    title "fmind/mlops-coding-skills 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-13", "2026-12-22"]
    y-axis "stars" 22 --> 25
    line [23, 24, 24]
```

2026-11-23 23 → 2026-12-22 24（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `9d7b87a45854` · [字段定义](../../DATASET.md)*
