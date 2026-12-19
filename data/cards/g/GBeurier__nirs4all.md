# GBeurier/nirs4all

⭐ 46 · Python · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/GBeurier/nirs4all) · 组织维护

**近红外光谱数据分析 Python 库：覆盖预处理到建模部署**

面向近红外光谱（NIRS）数据的机器学习框架，提供统一的数据加载、光谱预处理、模型训练与评估流程。内置 30+ 光谱变换（SNV、MSC、Savitzky-Golay 等）与 15+ PLS 变体模型，支持 scikit-learn、TensorFlow、PyTorch、JAX 多后端，通过声明式语法定义 pipeline，集成 Optuna 超参调优与 joblib 并行执行，训练后可导出为 .n4a 便携包。提供 pip 库与桌面版 Studio 两种形态，已在食品农业领域的发表论文中使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 30+ NIRS 专用光谱预处理变换与 15+ PLS 变体模型
- scikit-learn/TensorFlow/PyTorch/JAX 多后端集成
- 声明式 pipeline 语法，Optuna 调优与 joblib 并行
- 训练结果可导出为便携 .n4a 部署包

## 适用场景

- 用近红外光谱做成分含量回归或分类预测
- 批量比较多种预处理与模型组合的流水线实验
- 对光谱模型做 SHAP 可解释性分析与交叉验证
- 将训练好的光谱 pipeline 导出部署

## 场景标签

 · 领域:科研/光谱数据分析

## 证据(README 行号)

> L39: NIRS4ALL bridges the gap between spectroscopic data and machine learning by providing a unified framework for **dat
> L47: - **Multi-Backend ML** — Seamless integration with scikit-learn, TensorFlow, PyTorch, and JAX

## 星数曲线

```mermaid
xychart-beta
    title "GBeurier/nirs4all 星数(近 6 点)"
    x-axis ["2026-11-20", "2026-12-02", "2026-12-03", "2026-12-12", "2026-12-14", "2026-12-19"]
    y-axis "stars" 41 --> 47
    line [42, 43, 44, 45, 46, 46]
```

2026-11-20 42 → 2026-12-19 46（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `29c4bf5bb035` · [字段定义](../../DATASET.md)*
