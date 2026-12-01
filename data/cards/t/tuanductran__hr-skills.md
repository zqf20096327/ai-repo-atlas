# tuanductran/hr-skills

⭐ 94 · TypeScript · MIT · 推送 2026-11-19 · [GitHub](https://github.com/tuanductran/hr-skills) · [官网](https://hr-skills-web.vercel.app) · 个人维护

**面向 HR 团队的 Claude Agent Skills 领域知识库**

以 Markdown 为核心来源的 HR 领域 Agent Skills 库：按员工全生命周期（招聘、入离职、绩效、薪酬、学习发展）与战略分析、HR 技术与 AI、合规与越南劳动法等专项领域组织技能。每个技能由 SKILL.md、领域知识、提示模板和示例组成，可安装到 Claude Code 技能目录或上传至 Claude.ai 项目知识中按任务自动加载。使用 cp 命令或 npx/bunx CLI 分发；构建工具链仅用于校验与分发内容。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按 HR 功能域组织的 Agent Skills 集合，含路由指南与技能矩阵清单
- SKILL.md + 领域知识 + 提示模板 + 示例的统一技能结构
- 支持 Claude Code 自动发现加载与 Claude.ai 项目知识两种使用方式
- 提供 npx hr-skills 命令行包及 Bun/Turborepo 校验与发布工具链

## 适用场景

- 让 Claude 根据岗位生成胜任力导向的面试题
- 为招聘、绩效、合规等 HR 任务组合多个技能的工作流
- 在 Claude/ChatGPT 等 AI 工具中加载 HR 领域知识包

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: A comprehensive library of domain-specific Agent Skills for Human Resources professionals, designed for AI-powered H
> L9: HR Skills is a **Markdown-first HR knowledge and Agent Skills library**. Human-authored Markdown is the canonical so
> L120: Agent Skills are reusable prompt packages that extend AI assistants with specialized domain expertise.

## 星数曲线

```mermaid
xychart-beta
    title "tuanductran/hr-skills 星数(近 15 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-14", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-01"]
    y-axis "stars" 69 --> 96
    line [74, 75, 76, 71, 81, 82, 83, 85, 87, 88, 89, 92, 93, 94, 94]
```

2026-10-29 74 → 2026-12-01 94（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `43a65c9f55e9` · [字段定义](../../DATASET.md)*
