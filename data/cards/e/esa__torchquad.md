# esa/torchquad

⭐ 228 · Python · GPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/esa/torchquad) · [官网](https://www.esa.int/gsp/ACT/open_source/torchquad/) · 组织维护

**面向 ML 社区与研究组的多维 GPU 数值积分库**

基于 autoray 的数值积分模块，提供同一套 API 调用 PyTorch、JAX、TensorFlow 或 NumPy 作为数值后端，支持任意维度积分与全可微分计算。面向需要高维积分的机器学习社区和研究组（物理、应用金融、医学统计等）。安装需 Python 3.11+，后端不是硬依赖，CPU 可运行但针对 GPU 优化，GPU 支持仅在 NVIDIA CUDA 卡上经过测试，并提供 Monte Carlo、Sobol 准蒙特卡洛、高阶 Newton-Cotes、Gauss-Legendre、VEGAS 等积分器及多 GPU 使用方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单套 API 支持 PyTorch/JAX/TensorFlow/NumPy 四个后端，全可微分
- 提供 Monte Carlo、Sobol 准蒙特卡洛、Newton-Cotes、Gauss-Legendre、VEGAS 等积分器
- 支持通过 CUDA_VISIBLE_DEVICES 与多进程进行多 GPU 并行
- 支持批量向量化积分调用与日志级别配置

## 适用场景

- 为物理、金融、医学统计中的高维积分计算加速
- 在深度学习管线中做可微分数值积分
- 将大量被积函数批量积分以利用 GPU

## 场景标签

 · 领域:科学计算/数值方法

## 证据(README 行号)

> L46: The torchquad module allows utilizing GPUs for efficient numerical integration with PyTorch and other numerical Pyt
> L53: * autoray, which means the implemented quadrature supports NumPy and can be used for machine learning with modules 
> L60: * **Supporting science**: Multidimensional numerical integration is needed in many fields, such as physics (from pa

## 星数曲线

```mermaid
xychart-beta
    title "esa/torchquad 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-26"]
    y-axis "stars" 227 --> 230
    line [229, 228, 228]
```

2026-11-27 229 → 2026-12-26 228（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `67e848308286` · [字段定义](../../DATASET.md)*
