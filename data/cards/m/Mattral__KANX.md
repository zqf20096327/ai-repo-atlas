# Mattral/KANX

⭐ 38 · Python · Apache-2.0 · 推送 2026-11-21 · [GitHub](https://github.com/Mattral/KANX) · 个人维护

**TF/PyTorch 双后端的 Kolmogorov-Arnold 网络库，带部署配套**

提供 Kolmogorov-Arnold Networks（KAN）在 TensorFlow 与 PyTorch 上的实现，面向需要表格数据回归/拟合与模型可解释分析的开发者。机制包括 B-spline 向量化计算、网格校准（静态 fit_grid_to_data 与训练中 update_grid_from_samples）、按阈值/相对分数的边剪枝、边函数可视化（matplotlib 绘图与 HTML viewer）、float16/bfloat16 精度与 XLA 编译选项。附带 ONNX 导出、FastAPI /api/predict 服务、CLI、Docker/Kubernetes/Helm 配置与 Prometheus 指标。README 中的基准承认部分场景不优于 MLP/岭回归，MatrixKAN 为实验性且未使用批量化 GEMM。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- TensorFlow 与 PyTorch 双后端 KAN 实现，API 一致
- ONNX 导出、FastAPI 预测服务、Docker/Kubernetes/Helm 配置
- 网格校准、边剪枝、边函数绘图与 HTML viewer 可解释工具
- 提供与 MLP/岭回归的可复现基准脚本

## 适用场景

- 对表格数据做符号式回归与函数拟合
- 需要把 KAN 模型导出 ONNX 并部署为 REST 服务
- 查看每条边学到的 1-D 函数以理解模型结构

## 场景标签

 · 领域:机器学习/深度学习库

## 证据(README 行号)

> L3:  Kolmogorov-Arnold Networks for TensorFlow and PyTorch
> L41: 1. **Multi-Backend Support:** Native TensorFlow and PyTorch (`MatrixKAN`) implementations.
> L88: model.predict([[0.5, 0.2]])                     # → array([[1.04…]])

## 星数曲线

```mermaid
xychart-beta
    title "Mattral/KANX 星数(近 2 点)"
    x-axis ["2026-11-07", "2026-12-07"]
    y-axis "stars" 37 --> 39
    line [38, 38]
```

2026-11-07 38 → 2026-12-07 38（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `1bc38f3a430a` · [字段定义](../../DATASET.md)*
