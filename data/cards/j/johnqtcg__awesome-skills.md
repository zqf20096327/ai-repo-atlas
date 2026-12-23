# johnqtcg/awesome-skills

⭐ 32 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/johnqtcg/awesome-skills) · [官网](https://johnqtcg.github.io/awesome-skills/) · 个人维护 · 中文 README

**面向 AI 编码助手使用者的 53 个 Claude Code 技能工程体系**

一个 Claude Code 技能策展系统：收录 53 个可安装技能，覆盖 Go、测试、安全、CI/CD、数据库等方向，其中 16 个为多 agent 编排组件。每个技能配有双语设计说明、量化评估报告、511 个 golden 测试样本与 185 个 Python 测试文件做确定性回归，并提供从方法论到输出示例的五层文档结构。通过 npx skills CLI 安装，或手动复制到 .claude/skills 目录；兼容 Cursor、GitHub Copilot 等 15+ agent。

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

- 53 个可安装技能，含 16 个多 agent 编排组件（Go 评审 9 部、美股分析 7 部）
- 64 份双语量化评估报告，覆盖触发准确率、任务表现、token 成本
- 511 个 golden JSON 样本 + 185 个 Python 测试文件的确定性回归体系
- 五层可追溯结构：方法论→设计说明→技能→评估→真实输出示例

## 适用场景

- 为 Claude Code 或 Cursor 安装现成的代码评审、测试、CI 技能
- 参照方法论文档设计并量化评估自己的 AI 技能
- 用后端技能组合成从编码到合并的完整质量管线

## 场景标签

`精选清单` `提示工程` `编码 Agent` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L9: A curated system for **AI skill engineering** — not just a prompt collection. Built for Claude Code and applicable t
> L11: - **53** installable Claude Code skills spanning Go, testing, security, CI/CD, database, cache, infrastructure, res
> L82: `bestpractice/` → `rationale/` → `skills/` → `evaluate/` → `outputexample/`

## 星数曲线

```mermaid
xychart-beta
    title "johnqtcg/awesome-skills 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-11-29", "2026-12-04", "2026-12-23"]
    y-axis "stars" 29 --> 33
    line [30, 31, 32, 32]
```

2026-11-24 30 → 2026-12-23 32（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `547b0d439e9b` · [字段定义](../../DATASET.md)*
