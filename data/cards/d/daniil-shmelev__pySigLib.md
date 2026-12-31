# daniil-shmelev/pySigLib

⭐ 28 · C++ · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/daniil-shmelev/pySigLib) · [官网](https://pysiglib.readthedocs.io) · 个人维护

**面向时间序列研究者的 rough path 特征计算工具库**

将 path signatures、log-signatures、branched signatures 与 signature kernels 汇聚为一个加速计算库，提供 NumPy、PyTorch、JAX 三种后端接口；PyTorch 与 JAX 支持自动微分及 jit/vmap，CPU 走多线程 C++ 实现，GPU 走原生 CUDA。输入路径支持任意批量维度，计算在输入所在设备上执行。pip 安装，CUDA 支持通过附加安装选项启用，另提供 Julia 包装器与可引用的 arXiv 论文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- NumPy/PyTorch/JAX 三后端统一接口，无需跨框架移动数据
- PyTorch 与 JAX 自动微分，JAX 支持 jit/vmap/grad
- 多线程 C++ CPU 实现与原生 CUDA 执行
- 签名流支持在线更新与常数时间区间查询

## 适用场景

- 为深度学习模型计算时间序列的路径签名特征
- 在 GPU 上批量计算大规模路径的 signature kernels
- 在 PyTorch/JAX 训练流程中做端到端可微的签名运算
- 在线数据流上的增量签名更新与区间查询

## 场景标签

 · 领域:机器学习基础库/数值计算

## 证据(README 行号)

> L17: pySigLib brings path signatures, log-signatures, branched signatures, and
> L19: PyTorch, and JAX support, with automatic differentiation for PyTorch and
> L53: - A unified toolkit for rough path computations - signatures, log-signatures, branched signatures, and signature ke

## 星数曲线

```mermaid
xychart-beta
    title "daniil-shmelev/pySigLib 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-31"]
    y-axis "stars" 27 --> 29
    line [28, 28]
```

2026-12-01 28 → 2026-12-31 28（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `f992bf31a470` · [字段定义](../../DATASET.md)*
