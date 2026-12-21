# mljar/mljar-supervised

⭐ 3,308 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/mljar/mljar-supervised) · [官网](https://mljar.com) · 组织维护

**表格数据 AutoML Python 包：自动训练、调参与解释模型**

面向表格数据的 Python AutoML 包，自动完成模型训练、特征工程、超参调优与模型解释。内置线性模型、Random Forest、XGBoost、LightGBM、CatBoost，可经可选 extras 加入 RealMLP、TabM 及表格基础模型（Kumo、TabICLv2）。四种模式（Explain/Perform/Compete/Optuna）控制训练流程；每次运行自动生成 leaderboard 与含 SHAP、学习曲线、混淆矩阵的 HTML/Markdown/JSON 报告；支持公平性训练与将模型导出为 Mercury Web 应用。Python 3.11–3.14，CPU 即可运行基础功能。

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

- 自动训练与比较多族模型（经典 ML、神经架构、表格基础模型）并输出统一 leaderboard
- 自动生成模型报告：特征重要性、学习曲线、混淆矩阵、SHAP 解释
- Golden Features 构造与 features-goldmine 特征发现，自动处理缺失值与类别特征
- 公平性训练：按敏感特征报告组指标并尝试再加权缓解

## 适用场景

- 对表格数据快速训练并比较多个模型、自动生成模型文档
- 在 Compete 模式下做带嵌套验证的更广模型搜索
- 对分类模型做按群体分组的偏差评估与缓解实验
- 把训练好的模型导出为本地/可发布的预测 Web 应用

## 场景标签

`模型训练` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5:  A Python AutoML package to train models, discover features, and explain predictions.
> L43: python -m pip install "mljar-supervised==1.4.1"
> L280: |`Compete`|A broader model search with sampled nested validation on smaller data and greedy ensembles|

## 星数曲线

```mermaid
xychart-beta
    title "mljar/mljar-supervised 星数(近 13 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-15", "2026-12-18", "2026-12-21"]
    y-axis "stars" 3304 --> 3310
    line [3306, 3308, 3307, 3306, 3305, 3306, 3307, 3308, 3309, 3308, 3309, 3308, 3308]
```

2026-11-22 3,306 → 2026-12-21 3,308（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `573e2a8c9318` · [字段定义](../../DATASET.md)*
