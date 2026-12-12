# brucefan1983/GPUMD

⭐ 881 · Cuda · 推送 2026-12-11 · [GitHub](https://github.com/brucefan1983/GPUMD) · [官网](https://gpumd.org/dev) · 组织维护

**科研人员的 GPU 分子动力学模拟与机器学习势训练包**

基于 CUDA 实现的通用分子动力学软件包，包含三个可执行程序：gpumd 执行经验势或 NEP 模型的动力学模拟与静态计算，nep 负责 NEP 模型的训练与预测，nesk 支持神经 Slater-Koster 紧束缚模型的训练与能带预测。应用涵盖热输运、热力学与力学性质、晶格动力学、冲击压缩、路径积分分子动力学和粗粒化模拟。需从源码编译，NVIDIA/CUDA 为默认构建路径，另支持 CMake 构建与 AMD GPU（ROCm/HIP）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个主程序：gpumd（模拟）、nep（NEP 训练/预测）、nesk（NeSK 训练/能带预测）
- 支持经验原子间势与神经演化势（NEP），提供 NEP_CPU 版本及 LAMMPS 接口
- 配套 nep-data 已发布模型库与 potentials/ 势文件
- 多 GPU 执行与 GPU 选择，另提供 ROCm/HIP 的 AMD GPU 构建

## 适用场景

- 计算材料的热输运与晶格动力学性质
- 训练 NEP 机器学习势并用于原子模拟
- 冲击压缩与路径积分分子动力学研究
- 在 Colab 上跑通 NEP 构建到模拟的完整工作流

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L7: GPUMD is a high-performance, general-purpose molecular dynamics package implemented on GPUs. It supports empirical i
> L16: |`nep`|Training and prediction with NEP models.|`nep.in` and datasets such as `train.xyz`.|
> L25: For the NVIDIA/CUDA build, you need a CUDA-capable NVIDIA GPU, a compatible NVIDIA driver and CUDA toolkit, a suppo

## 星数曲线

```mermaid
xychart-beta
    title "brucefan1983/GPUMD 星数(近 15 点)"
    x-axis ["2026-11-13", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 863 --> 882
    line [864, 865, 867, 868, 869, 871, 872, 873, 874, 875, 876, 877, 879, 881, 881]
```

2026-11-13 864 → 2026-12-12 881（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `9cbbadf478d2` · [字段定义](../../DATASET.md)*
