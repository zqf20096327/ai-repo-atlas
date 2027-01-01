# GBeurier/nirs4all

⭐ 46 · Rust · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/GBeurier/nirs4all) · [官网](https://nirs4all.org/) · 组织维护

**近红外光谱数据分析的 Python 库，供科研人员建模预测**

面向近红外光谱（NIRS）数据的机器学习框架，覆盖数据加载、预处理、模型训练与评估全流程：内置 SNV、MSC、Savitzky-Golay 等 30+ 光谱变换，15+ 种 PLS 变体模型，以及 Kennard-Stone、SPXY 等划分方法。通过声明式语法定义 pipeline，支持 scikit-learn/TensorFlow/PyTorch/JAX 多后端、Optuna 超参优化、joblib 并行执行，训练后可导出为 .n4a 便携包，并提供 sklearn 兼容包装以接入 SHAP。另提供面向非编程用户的桌面版 nirs4all Studio（独立仓库）。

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

- 30+ NIRS 专属光谱预处理变换（SNV/MSC/Savitzky-Golay/OSC/EPO 等）
- AOM-PLS、POP-PLS、OPLS 等 15+ PLS 变体，支持自动算子选择
- 声明式 pipeline 语法，scikit-learn/TensorFlow/PyTorch/JAX 多后端
- 训练后导出 .n4a 便携包，NIRSPipeline 兼容 sklearn 与 SHAP

## 适用场景

- 用近红外光谱预测食品/农产品成分含量
- 在多个 PLS 与深度学习后端间批量对比建模
- 对光谱回归模型做 SHAP 可解释性分析
- 将训练好的光谱 pipeline 导出部署做预测

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L7: **A comprehensive Python library for Near-Infrared Spectroscopy data analysis**
> L39: NIRS4ALL bridges the gap between spectroscopic data and machine learning by providing a unified framework for **dat
> L45: - **NIRS-Specific Preprocessing** — SNV, MSC, Savitzky-Golay, Norris-Williams, wavelet denoise, OSC/EPO, and 30+ sp

## 星数曲线

```mermaid
xychart-beta
    title "GBeurier/nirs4all 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-12", "2026-12-14", "2027-01-01"]
    y-axis "stars" 42 --> 47
    line [43, 44, 45, 46, 46]
```

2026-12-02 43 → 2027-01-01 46（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `10ae44296451` · [字段定义](../../DATASET.md)*
