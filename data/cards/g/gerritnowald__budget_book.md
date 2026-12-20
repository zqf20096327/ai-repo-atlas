# gerritnowald/budget_book

⭐ 49 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/gerritnowald/budget_book) · [官网](https://gerritnowald.wordpress.com/2023/02/23/managing-spending-with-python-pandas/) · 个人维护

**个人银行流水导入、ML 自动分类与可视化仪表盘工具**

以本地 CSV 为数据库的个人银行流水管理工具：transaction_importer 从 comdirect API、Norisbank PDF 月报或导出的 CSV 导入交易，并使用机器学习模型按描述文本自动分类；transaction_editor 提供终端界面修正错误分类、拆分交易；Streamlit 仪表盘展示 KPI 卡片、旭日图、按月分类表与明细过滤。分类模型需用户用自身数据通过 Jupyter notebook 训练；comdirect API 导入功能已声明不再积极维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于交易描述文本的机器学习自动分类（sklearn）
- comdirect API、Norisbank PDF 报告、CSV 三种导入途径
- Streamlit 交互仪表盘：KPI 卡片、旭日图、按月分类表
- 终端界面修正分类与拆分交易

## 适用场景

- 替代 comdirect 在线 Finanzmanager 管理个人预算
- 自动分类并分析多年银行流水
- 可视化查看收支构成与月度趋势

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L7: - `transaction_importer` imports new transactions into the database (*comdirect bank*, *Norisbank* or from csv file)
> L8: They are categorized based on their description text using Machine Learning.
> L53: Later, Machine Learning is used to automatically categorize new transactions.
> L19: This is not a professional and easy to use budget planer and requires some programming knowledge and adaptation to 

## 星数曲线

```mermaid
xychart-beta
    title "gerritnowald/budget_book 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 48 --> 50
    line [49, 49]
```

2026-11-21 49 → 2026-12-20 49（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `28a69a2f8e09` · [字段定义](../../DATASET.md)*
