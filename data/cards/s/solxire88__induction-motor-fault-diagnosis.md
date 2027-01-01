# solxire88/induction-motor-fault-diagnosis

⭐ 4 · Jupyter Notebook · MIT · 推送 2026-12-24 · [GitHub](https://github.com/solxire88/induction-motor-fault-diagnosis) · 个人维护

**基于多传感器数据的感应电机故障分类机器学习流水线**

对三相感应电机的多传感器记录（3 个加速度计、1 个麦克风、1 个热电偶，42 kHz 采样）执行故障分类的机器学习流水线：将信号切分为 0.2 秒窗口、提取 119 个时域/频域/Hilbert 包络/温度特征，训练并比较 12 个估计器，支持二分类与 8 类多分类两项任务。以 10 个按序执行的 Jupyter notebook 组织，产出保存为 joblib 的最终 RandomForest 流水线；数据集不随仓库提供，需自行放置 553 MB 的 parquet 文件，完整运行含约 40 分钟超参搜索。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 119 维特征工程：时域统计、频谱形状与频带能量、Hilbert 包络、温度统计
- 12 个估计器基线对比与超参调优，含 GroupShuffleSplit 防泄漏切分
- 10 个按序执行的 notebook，随机性统一走 RANDOM_STATE=42
- 12 个 pytest 测试覆盖特征计算与窗口计数公式

## 适用场景

- 对实验室电机多传感器数据复现故障分类流程
- 学习从原始信号到保存模型的完整机器学习流水线组织方式
- 在类似数据上替换或扩展估计器与特征组

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L3: Classical-ML pipeline that classifies the health state of a three-phase induction motor from
> L5: **42 kHz**. Two tasks: **binary** (Healthy vs Faulty) and **multiclass** (8 fault codes).
> L68: - **Models**: 12 estimators (LogReg, kNN, GaussianNB, LinearSVM, RBF-SVM, DecisionTree, RandomForest, ExtraTrees, G

## 星数曲线

```mermaid
xychart-beta
    title "solxire88/induction-motor-fault-diagnosis 星数(近 2 点)"
    x-axis ["2026-12-26", "2027-01-01"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-26 4 → 2027-01-01 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `0c8ed2a3bda7` · [字段定义](../../DATASET.md)*
