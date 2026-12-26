# brycewang-stanford/AER-Skills

⭐ 69 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/brycewang-stanford/AER-Skills) · 个人维护 · 中文 README

**给经济学研究者的 AER 投稿全流程 agent skill 栈**

面向 AER、AER: Insights 与 AEJ 系列期刊的 agent skill 包，含 15 个 skill，覆盖选题、文献定位、识别策略、正文与引言写作、表图规范、复现包、投稿、模拟审稿与 R&R 回复。机制上以 12 步带门工作流组织，配有数值正确性断言、引用 Crossref 核验门、StatsPAI 工具绑定契约与 CI 强制的质量记分卡；skill 安装后自包含。仅面向实证/理论经济学稿件，明确不覆盖金融三大刊与纯理论栈。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 15 个 skill 覆盖选题到 R&R 回复的全生命周期
- 引用 groundedness 门：逐条对照 Crossref 验证的 bib 条目，杜绝幻觉引用
- 11+ 个可运行计量 demo 与 NUMERIC-CHECK 数值断言（DiD/IV/RDD/SCM/DML 等）
- 提供 Stata/R/Python 三套即插即用代码模板与项目脚手架

## 适用场景

- 为投 AER/AEJ 的实证论文走完从选题到投稿的 12 步工作流
- 投稿前用模拟审稿与一致性审计自查稿件
- 制作符合 AEA 政策的复现包
- 用脚手架生成带 Callaway-Sant'Anna DiD 示例的新论文项目

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L5:  面向 《美国经济评论》（AER）、 AER: Insights 及 AEJ 系列期刊的 agent skill 栈。
> L18: 面向 *American Economic Review*（AER）、*AER: Insights* 以及 *AEJ* 系列期刊的 **agent skill 包**：覆盖**选题、文献定位、正文写作、识别策略、表图规范、投稿、模
> L131: - **稿件必须先过自己的审稿人** — 一致性审计（`aer-consistency`）和对抗性模拟审稿（`aer-referee-sim`）是投稿前的硬门槛

## 星数曲线

```mermaid
xychart-beta
    title "brycewang-stanford/AER-Skills 星数(近 9 点)"
    x-axis ["2026-11-27", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-26"]
    y-axis "stars" 61 --> 70
    line [62, 63, 64, 65, 66, 67, 68, 69, 69]
```

2026-11-27 62 → 2026-12-26 69（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `9672a9858713` · [字段定义](../../DATASET.md)*
