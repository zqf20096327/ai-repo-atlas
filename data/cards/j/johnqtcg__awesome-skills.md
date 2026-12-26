# johnqtcg/awesome-skills

⭐ 32 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/johnqtcg/awesome-skills) · [官网](https://johnqtcg.github.io/awesome-skills/) · 个人维护 · 中文 README

**面向 AI 编码助手的 53 个 Claude Code 技能清单与评估体系**

一套面向 Claude Code 及其他 AI 编码助手的技能工程系统：收录 53 个可安装技能，覆盖 Go、测试、安全、CI/CD、数据库等领域，其中 16 个为多 agent 编排组件。每个技能配套中英双语设计说明、量化评估报告、511 个黄金测试样例与 185 个 Python 回归测试文件。通过 skills CLI 或手动复制 SKILL.md 到 .claude/skills 目录安装，任务匹配时自动激活。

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

- 53 个可安装技能，含 16 个多 agent 编排组件
- 五层可追溯结构：方法论→设计说明→技能→评估→输出示例
- 64 份中英量化评估报告与 511 个黄金测试样例的确定性回归
- skills CLI 安装，兼容 15+ 种 AI 编码 agent

## 适用场景

- 为 Claude Code 安装 Go 后端开发与代码评审技能
- 按量化评估报告挑选适合的技能
- 学习技能设计方法论并自建技能

## 场景标签

`精选清单` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L9: A curated system for **AI skill engineering** — not just a prompt collection. Built for Claude Code and applicable t
> L11: - **53** installable Claude Code skills spanning Go, testing, security, CI/CD, database, cache, infrastructure, res
> L40: - The repository exposes **53** installable skills in total.

## 星数曲线

```mermaid
xychart-beta
    title "johnqtcg/awesome-skills 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-04", "2026-12-26"]
    y-axis "stars" 29 --> 33
    line [30, 31, 32, 32]
```

2026-11-27 30 → 2026-12-26 32（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `4bd878b8c7d3` · [字段定义](../../DATASET.md)*
