# TsLu1s/atlantic

⭐ 34 · Python · MIT · 推送 2026-11-18 · [GitHub](https://github.com/TsLu1s/atlantic) · 个人维护

**面向监督学习表格数据的自动化预处理框架**

Atlantic 以 Python 库形式提供表格数据预处理自动化：推断任务类型（回归/二分类/多分类）、日期时间特征展开、编码（Label/IFrequency/OneHot）、缺失值插补（Simple/KNN/Iterative）、VIF 多重共线性过滤与基于 H2O AutoML 变量重要性的特征选择，各步骤按验证集得分择优。拟合后的管道可在新数据上复现相同步骤并保存重载。提供 AtlanticBuilder 逐级配置与 scikit-learn 风格的独立组件；H2O 特征选择需 Java 运行时，可通过 No-H2O 预设跳过。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 编码、插补、VIF 过滤按验证集得分自动选择，决策过程透明可查
- 基于 H2O AutoML 变量重要性的自动特征选择（可跳过）
- 拟合后的管道可在新数据上复现相同步骤，支持保存与重载
- 各预处理组件可独立使用，提供 fit/transform 接口

## 适用场景

- 表格数据建模前自动完成编码、插补与特征筛选
- 避免目标泄漏：最终变换器仅在训练行上拟合
- 低缺失或无 Java 环境下用预设配置快速出原型

## 场景标签

 · 领域:机器学习/数据预处理自动化

## 证据(README 行号)

> L21: The Atlantic project constitutes a comprehensive and objective approach to simplify and automate data processing th
> L25: - **Automated feature selection.** H2O AutoML variable importance keeps the features that carry the share of signal
> L77: - Each candidate is fitted on the train split and scored on the validation split, using tuned RandomForest, ExtraTr

## 星数曲线

```mermaid
xychart-beta
    title "TsLu1s/atlantic 星数(近 2 点)"
    x-axis ["2026-11-13", "2026-12-12"]
    y-axis "stars" 33 --> 35
    line [34, 34]
```

2026-11-13 34 → 2026-12-12 34（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `ef2934f2742f` · [字段定义](../../DATASET.md)*
