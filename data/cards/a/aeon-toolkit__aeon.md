# aeon-toolkit/aeon

⭐ 1,517 · Python · BSD-3-Clause · 推送 2026-12-31 · [GitHub](https://github.com/aeon-toolkit/aeon) · [官网](https://aeon-toolkit.org/) · 组织维护

**面向科研与开发者的时间序列机器学习 Python 工具包**

aeon 是兼容 scikit-learn API 的时间序列机器学习库，覆盖分类、回归、聚类、预测、异常检测、分割、相似性搜索、变换、距离度量与基准测试十个任务领域。许多算法由原始方法作者贡献维护，新方法常随论文发表同步入库；同一团队运行领域基准测试。需 Python 3.10+，通过 PyPI 安装，深度学习等可选依赖通过 extras 安装；部分模块（异常检测、预测、分割等）仍处于开发状态，弃用政策不一定适用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 十大任务领域统一 scikit-learn 兼容 API
- InceptionTime、HIVE-COTEv2.0、SETAR-Tree 等由原始作者贡献的实现
- Keras/TensorFlow 深度学习架构（networks 模块）
- 可复现的基准测试模块，发表于 JMLR (2024)

## 适用场景

- 对时间序列数据做分类、聚类或异常检测建模
- 时间序列预测，包括统计模型与深度学习方法
- 复现论文算法并进行基准比较实验

## 场景标签

`数据分析` `模型评测` · 领域:效率与自动化

## 证据(README 行号)

> L7: `aeon` is a scikit-learn compatible Python library for learning from time series.
> L8: It covers classification, regression, clustering, forecasting, anomaly detection,

## 星数曲线

```mermaid
xychart-beta
    title "aeon-toolkit/aeon 星数(近 18 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1483 --> 1520
    line [1486, 1487, 1489, 1490, 1491, 1492, 1499, 1500, 1501, 1502, 1505, 1506, 1507, 1508, 1511, 1512, 1517, 1517]
```

2026-12-04 1,486 → 2027-01-02 1,517（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `42de85669277` · [字段定义](../../DATASET.md)*
