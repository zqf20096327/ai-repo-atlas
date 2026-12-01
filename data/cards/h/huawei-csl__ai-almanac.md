# huawei-csl/ai-almanac

⭐ 10 · Python · BSD-3-Clause-Clear · 推送 2026-10-01 · [GitHub](https://github.com/huawei-csl/ai-almanac) · [官网](https://almanac.huawei-csl.com/) · 组织维护

**帮研究者追踪 AI 论文热度与研究趋势的周更榜单**

The AI Almanac 是一个周更的 AI 研究追踪站点，收集 arXiv 上的新 AI 论文，按早期引用量、作者学术记录、主题、文本特征和 GitHub 活动等信号进行排序，并将论文引入的想法与方法聚类，展示各研究方向的增长趋势。仓库包含站点源码：React 前端、FastAPI 后端（读 SQLite 表）和生成该表的周度构建脚本。运行需要 Python 3.12 与 Node 22；数据文件本身不在仓库内。基于 GitScholar 数据集。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | BSD-3-Clause-Clear |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- arXiv 新论文按引用、作者记录、GitHub 活动等信号排序的排行榜（周/月/季/年）
- 研究想法按六个月至两年的相对增长或预测排序的趋势视图
- 每周发布构建生成只读 SQLite 表，前端 React + 后端 FastAPI

## 适用场景

- 每周查看新发布的 AI 论文排行
- 跟踪某个研究想法在过去一到两年的增长情况
- 本地运行站点代码或向项目提 issue 反馈

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L11: **The AI Almanac's goal is to help researchers and the broader AI community get a clear, up-to-date view of the dir
> L13: It collects public information about new AI papers on arXiv and ranks them using signals from the academic world an
> L21: - 🏆 **Leaderboard**: the new AI papers posted to arXiv over the last week, month, quarter or year, ranked on what i

## 星数曲线

```mermaid
xychart-beta
    title "huawei-csl/ai-almanac 星数(近 3 点)"
    x-axis ["2026-10-18", "2026-11-30", "2026-12-01"]
    y-axis "stars" 7 --> 11
    line [8, 10, 10]
```

2026-10-18 8 → 2026-12-01 10（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `2fdd5c2e4304` · [字段定义](../../DATASET.md)*
