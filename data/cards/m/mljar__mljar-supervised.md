# mljar/mljar-supervised

⭐ 3,309 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/mljar/mljar-supervised) · [官网](https://mljar.com) · 组织维护

**表格数据 AutoML 库：训练、调参、解释并生成文档**

面向表格数据的 Python AutoML 包：训练多族模型（经典 ML、RealMLP/TabM 神经架构、Kumo/TabICLv2 表格基础模型）并比较验证结果，自动处理缺失值与类别特征、生成 golden features 与特征发现、超参数搜索、SHAP 解释与每轮运行的 leaderboard/HTML 报告。支持公平性指标评估与重加权训练，可将模型导出为 Mercury 预测 web 应用。提供 Explain/Perform/Compete/Optuna 四种模式；神经与基础模型需可选 extras 安装，权重首次使用时下载。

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

- 三类模型族经同一 Python 接口比较，结果汇总于 leaderboard
- 自动特征工程：golden features、特征发现与特征选择
- 每次运行生成 HTML 报告，含特征重要性、学习曲线、混淆矩阵与 SHAP 解释
- 公平性训练：敏感特征分组指标与重加权候选

## 适用场景

- 在表格数据上自动训练和比较多个模型并得到报告
- 为业务数据生成可部署的预测 web 界面
- 评估并缓解模型在敏感群体上的偏差

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L5:  A Python AutoML package to train models, discover features, and explain predictions.
> L18: algorithms in MLJAR AutoML. Compare three model families through the same Python
> L180: Use familiar algorithms or add neural and pretrained models. AutoML compares

## 星数曲线

```mermaid
xychart-beta
    title "mljar/mljar-supervised 星数(近 12 点)"
    x-axis ["2026-11-17", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-15", "2026-12-16"]
    y-axis "stars" 3304 --> 3310
    line [3306, 3308, 3307, 3306, 3305, 3306, 3307, 3308, 3309, 3308, 3309, 3309]
```

2026-11-17 3,306 → 2026-12-16 3,309（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `0daa7c848cb2` · [字段定义](../../DATASET.md)*
