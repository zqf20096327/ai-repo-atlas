# nikkunit01/urban-bus-delay-prediction

⭐ 3 · Python · 推送 2026-12-21 · [GitHub](https://github.com/nikkunit01/urban-bus-delay-prediction) · 个人维护

**基于运营数据预测城市公交到站延误的研究项目**

源自马其顿大学硕士论文的数据科学研究项目，针对意大利热那亚 AMT 公交网络预测站点级延误。整合 AVL 运营记录、GTFS 站点信息与 Open-Meteo 气象数据，构建 12 个特征，按时间顺序划分评估以防泄漏；实现历史平均、线性回归、随机森林、XGBoost、LSTM 与图增强 GRU 六种模型并报告 MAE/RMSE/R²，配套 SHAP、GNNExplainer 等可解释性分析与地理空间可视化。原始 AVL 数据不随仓库分发，复现需自备数据；定位为研究原型而非实时预测系统。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六种模型对比：统计基线、树集成、LSTM、图增强 GRU
- SHAP 全局/局部重要性与 GNNExplainer 可解释性分析
- 时间序列交叉验证与仅训练集预处理的防泄漏评估协议
- ETL、EDA、地理空间分析的完整流水线脚本

## 适用场景

- 复现公交延误预测的建模与评估流程
- 参考其特征工程与防泄漏时序评估方法
- 借鉴 GTFS/AVL/GPS 数据与气象数据的整合方案

## 场景标签

 · 领域:智能交通/科研

## 证据(README 行号)

> L19: - Predict stop-level bus delays using operational, temporal, spatial and meteorological features.
> L298: - The implementation is a research prototype rather than a production-ready real-time prediction system.

## 星数曲线

```mermaid
xychart-beta
    title "nikkunit01/urban-bus-delay-prediction 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-25 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `56d3b8a3e763` · [字段定义](../../DATASET.md)*
