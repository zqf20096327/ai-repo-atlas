# intel/npu-nn-cost-model

⭐ 35 · C++ · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/intel/npu-nn-cost-model) · 组织维护

**面向开发者的 NPU 神经网络负载性能开销建模库**

VPUNN 是一个基于神经网络的开销模型库，用于对 VPU/NPU 设备上的神经网络工作负载进行性能开销预测，支持 C++（CMake 集成、find_package 安装）与 Python（pip 安装、scikit-build 编译 C++ 绑定）两种使用方式。构建需 GCC>9，可选 Intel oneAPI MKL 或 OpenBLAS 作为 BLAS 后端。README 列出部分训练未覆盖或误差较大的配置（如 NPU2.0 不可用、特定 ISI/分片组合在运行时被替换），并附可引用的论文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于神经网络的 VPU/NPU 工作负载性能开销预测模型
- 提供 C++ CMake 集成与 Python pip 两种使用方式
- 支持 MKL/OpenBLAS 可选 BLAS 后端与线程模式配置
- 附论文引用及未覆盖配置的运行时替换说明

## 适用场景

- 在 NPU 上部署前估计神经网络层的运行开销
- 为工作负载选择最优 MPE 模式与切分策略
- 将开销模型集成进自有 C++ 或 Python 编译/分析工具链

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: A NN-Based Cost Model for VPU Devices. For additional information about model setup and training, please refer this 
> L91: ## Using the cost model: Python
> L247: ## Notice about configurations not covered by training, or with greater errors.

## 星数曲线

```mermaid
xychart-beta
    title "intel/npu-nn-cost-model 星数(近 2 点)"
    x-axis ["2026-11-12", "2026-12-11"]
    y-axis "stars" 34 --> 36
    line [35, 35]
```

2026-11-12 35 → 2026-12-11 35（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `36d1a4da0e4f` · [字段定义](../../DATASET.md)*
