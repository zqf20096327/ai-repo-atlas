# noahgift/spot_price_machine_learning

⭐ 25 · Jupyter Notebook · MIT · 推送 2026-12-24 · [GitHub](https://github.com/noahgift/spot_price_machine_learning) · [官网](https://www.amazon.com/Pragmatic-AI-Introduction-Cloud-based-Learning/dp/0134863860) · 个人维护

**为开发者提供 AWS Spot 实例价格分析与推荐的工具**

基于 AWS 账户凭证的命令行工具与 Jupyter Notebook，包含 Spot Price ML 与 Spot Price Launcher 两个 CLI：前者按中位价格历史与每 ECU 价格描述 Spot 实例，用 KNN 等机器学习方法给出替代实例推荐，后者可启动定时自终止的 Spot 实例。配套 Seaborn 可视化 Notebook，通过 make setup/install/lint/test 运行，需 AWS credentials profile。内容对应《Pragmatic AI》第 9 章。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- spot-price-ml.py describe 按中位价格与每 ECU 价格描述实例
- recommend 命令给出机器学习的替代实例推荐
- spot_launcher.py 启动定时自终止的 Spot 实例
- 提供 Jupyter Notebook 版本与 Seaborn 图表

## 适用场景

- 为我的分析任务挑选性价比合适的 Spot 实例类型
- 为常用 Spot 实例找替代机型
- 启动限时自动终止的 Spot 实例跑短任务

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: Machine Learning for Spot Prices Command-Line Tool and Jupyter Notebook. This material is covered in Chapter 9 of Pr
> L54: ### Get Machine Learning Based Recommendations on Substitutes for Your Favorite Spot Instance

## 星数曲线

```mermaid
xychart-beta
    title "noahgift/spot_price_machine_learning 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-11-26 25 → 2026-12-25 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `c64375f10638` · [字段定义](../../DATASET.md)*
