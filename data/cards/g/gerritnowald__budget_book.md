# gerritnowald/budget_book

⭐ 49 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/gerritnowald/budget_book) · [官网](https://gerritnowald.wordpress.com/2023/02/23/managing-spending-with-python-pandas/) · 个人维护

**给个人用户的银行交易本地记账与机器学习自动分类工具**

以本地 CSV 数据库存储银行交易，通过两个独立脚本管理：transaction_importer 从 comdirect API、Norisbank PDF 账单或导出的 CSV 导入新交易，并用 sklearn 训练的机器学习模型按描述文本自动分类；transaction_editor 提供命令行界面修正错误分类、拆分交易。Streamlit 仪表盘提供 KPI 卡片、旭日图、按月分类表等分析视图。作者因 comdirect 停用 Finanzmanager 而开发，需一定编程知识并自行配置 config.ini。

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

- 基于 sklearn 的交易描述文本自动分类，用户可用 notebook 自行训练模型
- comdirect API 导入、Norisbank PDF 账单解析与 CSV 文件导入三种数据来源
- Streamlit 交互式仪表盘：KPI 卡片、旭日图、按月分类表、月度柱状图
- 命令行界面用于修正分类与拆分交易

## 适用场景

- 替代被银行下线的在线预算规划功能，本地管理个人账单
- 自动分类银行交易后修正错误标签
- 用仪表盘分析各分类月度支出

## 场景标签

 · 领域:个人财务/记账工具

## 证据(README 行号)

> L3: Banking transactions are stored into a csv database, categorized and analyzed using an interactive dashboard.
> L8: They are categorized based on their description text using Machine Learning.
> L19: This is not a professional and easy to use budget planer and requires some programming knowledge and adaptation to 

## 星数曲线

```mermaid
xychart-beta
    title "gerritnowald/budget_book 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 48 --> 50
    line [49, 49]
```

2026-11-22 49 → 2026-12-21 49（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `1cc09d36ab26` · [字段定义](../../DATASET.md)*
