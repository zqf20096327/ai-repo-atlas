# johnqtcg/awesome-skills

⭐ 32 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/johnqtcg/awesome-skills) · [官网](https://johnqtcg.github.io/awesome-skills/) · 个人维护 · 中文 README

**面向 AI 编程助手的 53 个 Claude Code 技能策展与评测体系**

以技能工程为核心的策展系统：收录 53 个可安装的 Claude Code 技能，覆盖 Go、测试、安全、CI/CD、数据库、多智能体评审等领域；配套中英双语设计理据文档 48 篇、量化评测报告 64 份、511 个 golden 测试夹具与 185 个 Python 测试文件做确定性回归。支持通过 skills CLI 或手动复制到 .claude/skills 目录安装，兼容 Claude Code、Cursor、GitHub Copilot 等 15+ 个 agent。包含方法论、理据、评测、输出示例五层结构。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 53 个可安装技能，含 16 个多智能体编排组件（Go 评审 9 件套、美股分析 7 件套）
- 64 份带量化指标的评测报告（触发准确率、任务表现、token 成本效益）
- 511 个 golden 测试夹具 + 185 个 Python 测试文件构成的确定性回归体系
- bestpractice→rationale→skills→evaluate→outputexample 五层可追溯结构，中英双语

## 适用场景

- 为 Claude Code 等 AI 编程助手安装现成的代码评审与测试技能
- 学习如何设计与量化评测 agent 技能的方法论
- 将后端技能组合成从编码到合并的完整质量流水线

## 场景标签

`精选清单` `模型评测` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L9: A curated system for **AI skill engineering** — not just a prompt collection. Built for Claude Code and applicable t
> L11: - **53** installable Claude Code skills spanning Go, testing, security, CI/CD, database, cache, infrastructure, res
> L40: - The repository exposes **53** installable skills in total.

## 星数曲线

```mermaid
xychart-beta
    title "johnqtcg/awesome-skills 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-11-29", "2026-12-04", "2026-12-21"]
    y-axis "stars" 29 --> 33
    line [30, 31, 32, 32]
```

2026-11-22 30 → 2026-12-21 32（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `3fb3150676d9` · [字段定义](../../DATASET.md)*
