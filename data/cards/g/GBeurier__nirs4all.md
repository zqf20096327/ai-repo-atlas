# GBeurier/nirs4all

⭐ 46 · Python · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/GBeurier/nirs4all) · 组织维护

**面向科研人员的近红外光谱 ML 建模 Python 库**

面向近红外光谱（NIRS）数据的 Python 库，统一覆盖数据加载、光谱预处理、模型训练与评估：内置 SNV、MSC、Savitzky-Golay 等 30+ 光谱变换，AOM-PLS、OPLS、MBPLS 等 15+ PLS 变体，以及 Kennard-Stone、SPXY 等划分方法；通过 scikit-learn、TensorFlow、PyTorch、JAX 多后端建模，支持 Optuna 调参与 joblib 并行，提供 SHAP 解释与 `.n4a` 部署导出。提供 pip 安装、Docker 镜像与源码安装；另有面向非编程用户的桌面版 nirs4all Studio（独立仓库）。CeCILL-2.1 或 AGPL-3.0 双许可。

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
- 声明式流水线语法与 Optuna 超参调优、joblib 并行
- SHAP 解释与 .n4a 便携部署包导出

## 适用场景

- 对食品、农产品等近红外光谱做成分含量回归预测
- 比较多种预处理组合与 PLS/深度学习模型的预测性能
- 用 SHAP 解释光谱模型的特征贡献
- 将训练好的光谱流水线导出为可部署包

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L7: **A comprehensive Python library for Near-Infrared Spectroscopy data analysis**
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `1939bbb946fb` · [字段定义](../../DATASET.md)*
