# johnqtcg/awesome-skills

⭐ 32 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/johnqtcg/awesome-skills) · [官网](https://johnqtcg.github.io/awesome-skills/) · 个人维护 · 中文 README

**面向 AI 编码助手用户的 53 个可安装 Claude Code 技能库**

该项目提供一套面向 Claude Code 的可安装技能集合，覆盖 Go、测试、安全、CI/CD、数据库、缓存、基础设施、研究、文档、规划与多 Agent 评审等领域，共 53 个技能，其中 16 个为多 Agent 组件。除技能本身外，还提供设计方法论文档（中英双语）、逐技能设计说明（48 篇）、64 份量化评测报告、519 个 golden 测试固件与 195 个 Python 测试文件用于确定性回归。可通过 npx skills CLI 或手动复制目录安装，兼容 Cursor、GitHub Copilot 等 15+ 编码助手。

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

- 53 个可安装技能，含 16 个多 Agent 编排组件（9 部分 Go 评审系统与 7 部分美股分析系统）
- 五层可追溯结构：方法论→设计说明→技能→评测报告→真实输出示例
- 519 个 golden 固件 + 195 个 Python 测试文件构成确定性回归体系
- 量化评测框架覆盖触发准确率、真实任务表现与 token 成本效益

## 适用场景

- 为 Claude Code 或其他 AI 编码助手查找可复用的工程技能
- 按方法论文档学习如何设计与评测 AI 技能
- 将后端技能组合成从编码到合并的完整质量流水线
- 用确定性回归测试维护自有技能的质量

## 场景标签

`精选清单` `多智能体` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L9: A curated system for **AI skill engineering** — not just a prompt collection. Built for Claude Code and applicable t
> L11: - **53** installable Claude Code skills spanning Go, testing, security, CI/CD, database, cache, infrastructure, res
> L111: ### 4. A quantitative evaluation framework

## 星数曲线

```mermaid
xychart-beta
    title "johnqtcg/awesome-skills 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 31 --> 33
    line [32, 32]
```

2026-12-04 32 → 2027-01-02 32（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `bc772565a7d5` · [字段定义](../../DATASET.md)*
