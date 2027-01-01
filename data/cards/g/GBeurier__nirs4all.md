# GBeurier/nirs4all

⭐ 46 · Rust · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/GBeurier/nirs4all) · [官网](https://nirs4all.org/) · 组织维护

**近红外光谱与化学计量学机器学习流水线库，面向科研人员**

统一框架连接光谱数据与机器学习，覆盖数据加载、光谱预处理（SNV、MSC、Savitzky-Golay 等 30+ 变换）、模型训练与评估。内置 15+ PLS 变体，支持 scikit-learn、TensorFlow、PyTorch、JAX 多后端，提供声明式流水线语法、并行折执行、超参搜索、SHAP 解释及导出为 .n4a 可移植模型包。同一模型可在 Python、R、JavaScript/WebAssembly、Rust、MATLAB/Octave 中预测。另有桌面版 nirs4all Studio（独立仓库）。许可证为 CeCILL-2.1 或 AGPL-3.0 双许可。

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

- 30+ NIRS 专用光谱预处理变换与 15+ PLS 变体
- 多后端 ML：scikit-learn/TensorFlow/PyTorch/JAX
- 模型导出为 .n4a 包，跨 5 种语言共享预测
- SHAP 解释与预测区间校准 API

## 适用场景

- 对近红外光谱数据做回归/分类建模与交叉验证
- 在食品或农业研究中预测成分含量（如山药淀粉直链含量）
- 把训练好的光谱模型部署到其他语言环境预测
- 比较多个预处理与模型组合的流水线实验

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L52: NIRS4ALL bridges the gap between spectroscopic data and machine learning by providing a unified framework for **dat
> L60: - **Multi-Backend ML**: Seamless integration with scikit-learn, TensorFlow, PyTorch, and JAX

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `036105a03d3d` · [字段定义](../../DATASET.md)*
