# larchanka/skills

⭐ 114 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/larchanka/skills) · [官网](https://larchanka.com) · 个人维护

**面向开发自动化的 13 个独立 agent 技能集合**

该仓库收录 13 个自包含的 agent 技能项目，覆盖多 agent 协作开发循环（规划/开发/审查/发布）、五维代码审查、代码库上下文与 AGENTS.md 生成、邮件分诊、HTML 工件构建、浏览器自动化测试、任务分解、重构质量门（CRAP 分数/克隆检测/变异测试）及 Slack 操作脚本等。每个技能附 SKILL.md 文档，可按需单独克隆使用。README 列出按技能划分的运行时与服务 CLI 依赖，提供 macOS/Homebrew 与 Ubuntu 的安装指引。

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

- 13 个自包含技能，每个独立含实现与文档（SKILL.md）
- agent-loop：纯编排的多 agent 规划-开发-审查-发布循环
- refactoring 定义四个质量门：risk-gate、clone-check、mutant-gate、simplification-gate
- 依赖清单按技能划分并给出 Homebrew 与 apt 安装命令

## 适用场景

- 用多 agent 循环以 TDD 方式实现并发布功能
- 为既有代码库生成 AI 上下文与结构化文档
- 自动化 Gmail 邮件分诊与 Slack 工作区操作
- 按质量门执行不改变行为的重构流程

## 场景标签

`多智能体` `编码 Agent` `代码审查` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L10: This repository is a collection of independent skills and tools for software development and automation. Each skill
> L12: ## Available Skills
> L157: Each skill is standalone - clone or use the specific skill you need. See the individual `SKILL.md` files for detai

## 星数曲线

```mermaid
xychart-beta
    title "larchanka/skills 星数(近 14 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-29", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-23"]
    y-axis "stars" 59 --> 119
    line [64, 65, 66, 72, 98, 104, 106, 107, 108, 110, 112, 113, 114, 114]
```

2026-11-24 64 → 2026-12-23 114（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `503548ef7c83` · [字段定义](../../DATASET.md)*
