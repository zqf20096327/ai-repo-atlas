# brycewang-stanford/AER-Skills

⭐ 66 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/brycewang-stanford/AER-Skills) · 个人维护 · 中文 README

**面向 AER/AEJ 稿件的经济学 agent skill 栈**

为《美国经济评论》系列期刊投稿流程构建的 agent skill 包，含 15 个 skill，覆盖选题、文献定位、识别策略、正文与引言写作、表图规范、AEA 复现包、模拟审稿与 R&R 回复。机制上提供 12 步带门工作流、Crossref 引用核验、47 条数值断言 demo 与 272 个单元测试，v1.5 起 skill 安装后自包含捆绑参考文档。通过 Claude Code 插件或脚本安装，不适用于金融三大刊与纯理论栈。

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

- 15 个 skill 覆盖从选题到 R&R 回复的全生命周期
- 引用 groundedness 门：每条引用须解析到 Crossref 验证的 bib 条目
- 11 个可运行数值 demo 共 47 条 NUMERIC-CHECK 断言
- 对抗性模拟审稿（aer-referee-sim）与全稿一致性审计作为投稿前硬门

## 适用场景

- 准备向 AER/AER: Insights/AEJ 投稿的实证经济学论文
- 构建 AEA 政策合规的复现包
- 投稿前做内部模拟审稿与一致性审计
- 撰写 R&R 回复信

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L5:  面向 《美国经济评论》（AER）、 AER: Insights 及 AEJ 系列期刊的 agent skill 栈。
> L18: 面向 *American Economic Review*（AER）、*AER: Insights* 以及 *AEJ* 系列期刊的 **agent skill 包**：覆盖**选题、文献定位、正文写作、识别策略、表图规范、投稿、模

## 星数曲线

```mermaid
xychart-beta
    title "brycewang-stanford/AER-Skills 星数(近 8 点)"
    x-axis ["2026-11-14", "2026-11-16", "2026-11-19", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 61 --> 67
    line [62, 63, 62, 63, 64, 65, 66, 66]
```

2026-11-14 62 → 2026-12-13 66（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `d5bb4a77609b` · [字段定义](../../DATASET.md)*
