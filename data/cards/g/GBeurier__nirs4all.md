# GBeurier/nirs4all

⭐ 46 · Python · AGPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/GBeurier/nirs4all) · 组织维护

**近红外光谱数据建模与预测的 Python 库**

面向近红外光谱（NIRS）数据的机器学习分析库，覆盖数据加载、预处理、模型训练与评估全流程。内置 30+ 光谱变换（SNV、MSC、Savitzky-Golay、Norris-Williams 等）、15+ PLS 变体模型及 Kennard-Stone/SPXY 等划分方法；通过声明式管道语法组合工作流，支持 scikit-learn、TensorFlow、PyTorch、JAX 多后端、Optuna 调参、joblib 并行与 `.n4a` 部署导出。另提供独立桌面应用 nirs4all Studio（单独仓库）。已用于已发表研究。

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

- 30+ NIRS 专用预处理变换与 15+ PLS 变体模型
- 声明式管道语法，多后端集成 scikit-learn/TensorFlow/PyTorch/JAX
- Optuna 超参调优与 joblib 多核并行执行
- 训练管道可导出为便携 .n4a 部署包，sklearn 兼容支持 SHAP

## 适用场景

- 用近红外光谱建立成分含量回归/分类预测模型
- 批量比较多种光谱预处理组合与模型变体
- 对训练好的光谱预测管道做导出与部署
- 用 SHAP 解释光谱模型的预测依据

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L7: **A comprehensive Python library for Near-Infrared Spectroscopy data analysis**
> L38: NIRS4ALL bridges the gap between spectroscopic data and machine learning by providing a unified framework for **dat
> L46: - **Multi-Backend ML** — Seamless integration with scikit-learn, TensorFlow, PyTorch, and JAX

## 星数曲线

```mermaid
xychart-beta
    title "GBeurier/nirs4all 星数(近 6 点)"
    x-axis ["2026-11-17", "2026-12-02", "2026-12-03", "2026-12-12", "2026-12-14", "2026-12-16"]
    y-axis "stars" 41 --> 47
    line [42, 43, 44, 45, 46, 46]
```

2026-11-17 42 → 2026-12-16 46（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `383c6dd6ed33` · [字段定义](../../DATASET.md)*
