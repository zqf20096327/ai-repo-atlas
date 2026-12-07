# gerritnowald/budget_book

⭐ 49 · Jupyter Notebook · MIT · 推送 2026-11-05 · [GitHub](https://github.com/gerritnowald/budget_book) · [官网](https://gerritnowald.wordpress.com/2023/02/23/managing-spending-with-python-pandas/) · 个人维护

**个人银行交易下载、ML 自动分类与支出分析脚本**

两个 Python 脚本管理银行交易：transaction_importer 通过 comdirect API 下载新交易并写入本地 CSV 数据库，基于描述文本用机器学习自动分类；transaction_editor 提供命令行界面修正分类、拆分交易。分析在 Jupyter notebook 中按时间范围生成支出报告（含 sunburst 图）。作者起因是 comdirect 下线其 Finanzmanager 预算工具，也可解析 Norisbank 月度 PDF 账单，或导入任意银行的 CSV 导出。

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

- comdirect API 自动下载交易并增量合并去重
- 基于交易描述文本的机器学习自动分类（sklearn）
- Norisbank 月度 PDF 账单解析导入
- Jupyter notebook 生成多时间范围支出报告

## 适用场景

- 替代银行自带的预算管理工具，本地管理交易数据
- 自动为银行交易打上支出类别标签
- 按年/月生成个人支出分析报告并导出留存

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L6: - `transaction_importer` downloads new transactions using the *comdirect bank* API and appends them to the database.
> L136: I started this personal project as the German *comdirect bank* abolished their online budget planer *Finanzmanager

## 星数曲线

```mermaid
xychart-beta
    title "gerritnowald/budget_book 星数(近 2 点)"
    x-axis ["2026-11-07", "2026-12-07"]
    y-axis "stars" 48 --> 50
    line [49, 49]
```

2026-11-07 49 → 2026-12-07 49（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `d4ae1d504ee5` · [字段定义](../../DATASET.md)*
