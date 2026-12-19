# papercopilot/paperlists

⭐ 978 · Python · 推送 2026-12-18 · [GitHub](https://github.com/papercopilot/paperlists) · [官网](https://papercopilot.com/) · 组织维护

**面向研究者：整合 46 个 AI/ML 会议 320 届论文与评审数据的 JSON 清单**

Paper Copilot 的数据仓库，将会议官网、论文集与 OpenReview 的公开信息整合为每个会议每年的 JSON 列表，覆盖 1987–2027 年 46 个会议共 320 届。字段含标题、摘要、作者、录用决定、评审分数与字数等；proceedings 清单仅含已发表论文，含公开评审的清单可能包含被拒与撤回投稿。文件托管于 GitHub 与 Hugging Face，提供 CSV 下载索引、croissant.json 元数据、Python 标准库示例脚本及本地搜索与 Streamlit 可视化应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 46 个会议 320 届（1987–2027）的 JSON 论文清单
- 字段覆盖论文信息、录用决定、评审评分与字数等
- GitHub 与 Hugging Face 双渠道托管，附 CSV 下载索引
- 提供 Python 标准库示例脚本与 Streamlit 本地搜索应用

## 适用场景

- 查找论文并查看其在各会议的录用结果
- 对比不同会议的评审分数与录用决定
- 研究某个领域的会议论文趋势

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: Find a paper, explore a research area or compare conference decisions.
> L6: JSON list per venue and year**. The collection covers 320 editions
> L13: Each file is a JSON array. Each row describes a paper or submission.

## 星数曲线

```mermaid
xychart-beta
    title "papercopilot/paperlists 星数(近 12 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-30", "2026-12-06", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 967 --> 979
    line [968, 969, 970, 971, 972, 973, 974, 975, 976, 977, 978, 978]
```

2026-11-20 968 → 2026-12-19 978（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `0d743b7797fe` · [字段定义](../../DATASET.md)*
