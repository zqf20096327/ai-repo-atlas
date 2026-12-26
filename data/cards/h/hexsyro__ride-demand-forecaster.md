# hexsyro/ride-demand-forecaster

⭐ 32 · Jupyter Notebook · 推送 2026-12-21 · [GitHub](https://github.com/hexsyro/ride-demand-forecaster) · 个人维护

**共享单车需求预测项目：对比四阶段特征工程的 RMSE**

以共享单车小时级需求数据为对象的教学型项目：用同一个 RandomForestRegressor（250 棵树、固定随机种子）分别在原始、编码、缩放、全量特征工程四种数据版本上训练，记录各阶段测试 RMSE。仓库提供 7 个 Kaggle notebook、src 流水线脚本（load_encode/scale/features/train_test）、数据字典与工程特征说明，最佳模型发布在 Hugging Face。使用前需自行从 Kaggle 下载数据集；README 指出随机划分存在乐观偏差，建议按时间划分。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一模型在四个数据阶段上的 RMSE 对比（952.5→221.5）
- 7 个逐步演示特征工程技术的 notebook
- 最佳模型发布于 Hugging Face（joblib 格式）
- src 脚本按顺序运行的完整流水线

## 适用场景

- 学习缺失值填补、独热编码、缩放、交互/多项式特征等技术
- 复现特征工程对树模型误差的影响实验
- 下载预训练模型预测共享单车小时需求量

## 场景标签

`数据分析` `教程课程` · 领域:效率与自动化

## 证据(README 行号)

> L5: This project uses a bike-share demand dataset (timestamp, weather conditions, temperature, humidity, wind speed, hol
> L28: The same model, `RandomForestRegressor(n_estimators=250, random_state=42)`, is trained on each data stage with an 8

## 星数曲线

```mermaid
xychart-beta
    title "hexsyro/ride-demand-forecaster 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-16", "2026-12-26"]
    y-axis "stars" 31 --> 34
    line [33, 32, 32]
```

2026-11-27 33 → 2026-12-26 32（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `ae94c67c43c8` · [字段定义](../../DATASET.md)*
