# ImmortalShubham/IPL-Intelligence-Engine

⭐ 20 · Python · 推送 2026-05-07 · [GitHub](https://github.com/ImmortalShubham/IPL-Intelligence-Engine) · 个人维护

**基于 26 万条 IPL 球数据的统计分析与机器学习教学项目**

以 2008–2020 年 IPL 260,920 条逐球投递记录（Kaggle 数据集）为对象的数据科学课程项目（LPU INT375 课业），覆盖数据清洗、缺失值处理、特征工程、IQR 离群值移除等完整 EDA 流程，执行单变量/双变量/多变量探索分析、线性回归建模（sklearn）与 Welch t 检验（scipy），产出 12 张可视化图表，结果通过 HTML5/CSS3/JS 构建的交互网站展示。技术栈为 Python 3.10+、Pandas、NumPy、Matplotlib、Seaborn、Scikit-learn、SciPy。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 260,920 条逐球数据的完整 EDA 流水线（清洗、缺失值、特征工程、IQR 去 outliers）
- 线性回归量化 over 序号与 run rate 关系（固定随机种子可复现）
- Welch t 检验对比 Powerplay 与 Death overs（p < 0.000001）
- 12 张可视化图表并以交互网站呈现

## 适用场景

- 学习 IPL 比赛数据的探索性分析流程
- 练习 sklearn 线性回归与 scipy 假设检验
- 复现 T20 局中阶段得分率差异的统计验证

## 场景标签

`数据分析` `教程课程` · 领域:效率与自动化

## 证据(README 行号)

> L14: This project was submitted as part of **INT375 — Data Science Tool Box: Python Programming** at Lovely Professional
> L29: - Ball-by-ball analysis of **260,920 IPL deliveries** across 13 seasons (2008–2020)
> L244: ## Tech Stack

## 星数曲线

```mermaid
xychart-beta
    title "ImmortalShubham/IPL-Intelligence-Engine 星数(近 4 点)"
    x-axis ["2026-12-25", "2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 17 --> 21
    line [18, 19, 20, 20]
```

2026-12-25 18 → 2027-01-02 20（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `a45ea3e576d5` · [字段定义](../../DATASET.md)*
