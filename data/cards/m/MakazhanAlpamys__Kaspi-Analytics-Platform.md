# MakazhanAlpamys/Kaspi-Analytics-Platform

⭐ 13 · TypeScript · 推送 2026-12-24 · [GitHub](https://github.com/MakazhanAlpamys/Kaspi-Analytics-Platform) · 个人维护

**面向 Kaspi.kz 卖家的电商数据分析平台，含销量预测模型**

对 Kaspi.kz 市场约 21 万商品做分析的 Web 应用：14 个页面、18 个 API 端点，覆盖仪表盘 KPI、目录检索与 CSV/XLSX 导出、品类与品牌对比、低竞争利基发现、ABC/Pareto 分析、价格差距计算与品类推荐。ML 部分为基于 GradientBoostingRegressor 的销量预测模型（特征为品类、品牌、价格、卖家数，数据集 R²=0.68）。技术栈 Next.js 16 + FastAPI + pandas，需 Python 3.10+ 与 Node.js 18+，从源码克隆运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 18 个 FastAPI 端点覆盖仪表盘、品类/品牌分析、利基与竞争分析
- GradientBoostingRegressor 销量预测（R²=0.68），含训练脚本 train_model.py
- 目录支持检索、筛选、排序与 CSV/XLSX 导出
- 提供 demo.mp4 演示录像

## 适用场景

- 分析 Kaspi.kz 上品类与品牌的收入、价格与评分分布
- 寻找低竞争的市场利基并获取选品建议
- 用预测模型估算商品销量，辅助定价决策
- 导出筛选后的商品数据为 CSV/XLSX 做进一步分析

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: A web app for analysing about 210,000 products from the Kaspi.kz marketplace: catalogue exploration, category and br
> L19: - **Sales prediction:** gradient-boosting model (R² = 0.68).

## 星数曲线

```mermaid
xychart-beta
    title "MakazhanAlpamys/Kaspi-Analytics-Platform 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-13", "2026-12-21", "2026-12-29"]
    y-axis "stars" 10 --> 14
    line [11, 12, 13, 13]
```

2026-11-30 11 → 2026-12-29 13（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `c51933fb8ef1` · [字段定义](../../DATASET.md)*
