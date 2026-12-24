# arielshakaramiro/trending-ai-repos

⭐ 23 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/arielshakaramiro/trending-ai-repos) · 个人维护

**每日追踪 GitHub AI 仓库趋势并生成周度分析报告**

由 GitHub Actions 每日抓取 GitHub trending 页面，抓取各仓库 topics 并用关键词/主题规则分类是否 AI 相关，逐日追加到 CSV；每周一生成报告，含语言占比、上升 topics（movers）、持续上榜仓库等图表。数据可通过 pandas 直接读取 raw CSV。提供 config.json 自定义 AI 判定标准与追踪范围，GitHub 页面变更时回退到 Search API。运行仅需 Python 与 requirements.txt 依赖，无需密钥。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GitHub Actions 自动化：每日采集 + 每周一自动生成周报
- CSV 逐日数据含 rank/stars/topics/license/is_ai 等字段，可编程读取
- 基于 topics 与关键词的 AI 分类规则可经 config.json 自定义
- trending 页面解析失败时回退到官方 Search API

## 适用场景

- 跟踪每天哪些 AI 仓库正在 GitHub 上走红
- 分析某周 AI 领域上升话题与主流语言分布
- 把趋势数据导入 pandas/notebook 做自己的分析

## 场景标签

`数据分析` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L3: A daily record of which AI repositories are trending on GitHub, with a weekly analysis of **which topics are rising*
> L101: 3. **Classify.** A repo counts as AI if it carries an AI topic (`llm`, `ai-agents`, `rag`, `mcp`, `computer-vision

## 星数曲线

```mermaid
xychart-beta
    title "arielshakaramiro/trending-ai-repos 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-12-02", "2026-12-03", "2026-12-15", "2026-12-24"]
    y-axis "stars" 18 --> 23
    line [19, 20, 21, 22, 22]
```

2026-11-25 19 → 2026-12-24 22（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `c1e5fc82cc63` · [字段定义](../../DATASET.md)*
