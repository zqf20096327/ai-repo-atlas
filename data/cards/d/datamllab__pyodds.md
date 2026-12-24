# datamllab/pyodds

⭐ 258 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/datamllab/pyodds) · 组织维护

**面向数据挖掘用户的端到端离群点检测 Python 系统**

由德州农工大学 DATA Lab 开发的端到端 Python 离群点检测系统，支持将数据保留在数据库内执行机器学习算法，无需导出数据。集成统计方法（KNN、LOF、OCSVM 等 9 种）、深度学习方法（autoencoder、DAGMM）与时序方法（LSTMAD 等），统一 API，含拟合、预测、异常评分、评估指标输出与可视化。后端可选 TDengine 或 Apache IoTDB，支持静态与时序数据的滑动窗口分析，并称首次将自动机器学习引入离群点检测。要求 Python 3.6+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统计/机器学习/深度学习三类离群检测算法统一 API
- 数据不出库的 in-database 机器学习执行
- 支持静态与时序数据的滑动窗口分段分析
- 后端可选 TDengine 或 Apache IoTDB

## 适用场景

- 对时序数据做异常检测并输出评估指标
- 在不迁移数据的前提下于数据库内执行检测算法
- 对检测结果做分布与离群分数可视化

## 场景标签

 · 领域:数据挖掘/异常检测

## 证据(README 行号)

> L12: **PyODDS** is an end-to end **Python** system for **outlier** **detection** with **database** **support**. PyODDS p
> L18:  - **State-of-the-art Anomaly Detection Approaches** including **Statistical/Machine Learning/Deep Learning** model
> L180:  - **predict(X)**: Predict if instance in *X* is outlier or not.

## 星数曲线

```mermaid
xychart-beta
    title "datamllab/pyodds 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-12", "2026-12-24"]
    y-axis "stars" 256 --> 259
    line [257, 258, 258]
```

2026-12-02 257 → 2026-12-24 258（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `2d7dcc5063ae` · [字段定义](../../DATASET.md)*
