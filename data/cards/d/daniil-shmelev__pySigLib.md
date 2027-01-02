# daniil-shmelev/pySigLib

⭐ 28 · C++ · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/daniil-shmelev/pySigLib) · [官网](https://pysiglib.readthedocs.io) · 个人维护

**面向时序/数学计算的路径签名加速计算库**

pySigLib 将路径签名、log-signatures、branched signatures 与 signature kernels 集成到同一工具包，提供 NumPy/PyTorch/JAX 三种后端，支持自动微分与 jit/vmap，底层以多线程 C++ 或 CUDA 执行。计算在输入所在设备上运行，支持任意批维度路径与流式在线更新、常数时间区间查询。通过 pip 安装，另有提供 CPU 与 CUDA 库的 Julia 包装。配套论文与文档站点。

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

- 统一的粗糙路径计算工具包：签名、log-signatures、branched signatures、signature kernels
- NumPy/PyTorch/JAX 原生支持，PyTorch 与 JAX 支持自动微分（jit/vmap/grad）
- 多线程 C++ 与 CUDA 加速实现，计算在输入设备上执行
- 签名流支持在线更新与常数时间区间查询；提供 Julia ccall 包装

## 适用场景

- 在 PyTorch/JAX 深度学习模型中嵌入签名特征并端到端反向传播
- 对时序数据计算 signature kernels 作为核方法与度量
- 高性能批量路径签名计算（CPU/GPU）
- 在 Julia 项目中调用签名计算库

## 场景标签

 · 领域:机器学习/科学计算

## 证据(README 行号)

> L17: pySigLib brings path signatures, log-signatures, branched signatures, and
> L19: PyTorch, and JAX support, with automatic differentiation for PyTorch and

## 星数曲线

```mermaid
xychart-beta
    title "daniil-shmelev/pySigLib 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 27 --> 29
    line [28, 28]
```

2026-12-03 28 → 2027-01-02 28（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `9f56b3c1dcbe` · [字段定义](../../DATASET.md)*
