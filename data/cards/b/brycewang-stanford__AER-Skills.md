# brycewang-stanford/AER-Skills

⭐ 69 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/brycewang-stanford/AER-Skills) · 个人维护 · 中文 README

**面向经济学 top-5 期刊投稿的 agent skill 栈**

为 AER/AER:Insights/AEJ 稿件流程设计的 15 个 agent skill：覆盖选题、文献定位、识别策略（DiD/IV/RDD/SCM/DML）、正文与引言写作、表图规范、预注册、复现包、投稿与 R&R 回复。机制上以带门工作流组织：引用需 Crossref 核验、数值契约断言、模拟审稿评分门；每个 skill 自包含捆绑的 references 深度文件。安装为 Claude Code 插件或脚本复制，统计执行依赖可选的 StatsPAI Python 库。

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

- 15 个 skill 覆盖从选题到 R&R 回复的全生命周期
- 引用 groundedness 门与 47 条 NUMERIC-CHECK 数值契约断言
- v1.5 起 skill 安装后自包含，捆绑 references/*.md 深度文件
- 提供 Stata/R/Python 三套实证模板与 20+ 个可运行方法 demo

## 适用场景

- 准备向 AER 系期刊投稿并需符合 AEA 复现政策
- 在投稿前用模拟审稿与一致性审计自查稿件
- 搭建交错 DID、弱 IV 等识别策略的可复现实证项目

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L18: 面向 *American Economic Review*（AER）、*AER: Insights* 以及 *AEJ* 系列期刊的 **agent skill 包**：覆盖**选题、文献定位、正文写作、识别策略、表图规范、投稿、模
> L113: 更完整的安装说明见 docs/installation-claude.md
> L118: 可选 skill `aer-statspai` 会带着智能体用 StatsPAI 完成估计和稳健性审计，也可以自己直接调用。StatsPAI 是同一团队（Stanford REAP）开发的开源 Python 因果推断与计量库，`

## 星数曲线

```mermaid
xychart-beta
    title "brycewang-stanford/AER-Skills 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-19", "2027-01-01"]
    y-axis "stars" 61 --> 70
    line [62, 63, 64, 65, 66, 67, 68, 69, 69]
```

2026-12-03 62 → 2027-01-01 69（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 low · 依据 README sha `201522e7a482` · [字段定义](../../DATASET.md)*
