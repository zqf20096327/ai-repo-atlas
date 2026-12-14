# brucefan1983/GPUMD

⭐ 881 · Cuda · 推送 2026-12-12 · [GitHub](https://github.com/brucefan1983/GPUMD) · [官网](https://gpumd.org/dev) · 组织维护 · 中文 README

**GPU 上的分子动力学模拟包，含 NEP 机器学习势训练**

GPUMD 是运行在 NVIDIA GPU 上的通用分子动力学软件包，由 gpumd、nep、nesk 三个可执行程序组成，分别用于分子动力学/静态计算、NEP 神经演化势的训练与预测、以及 NeSK 紧束缚模型训练与能带预测。应用覆盖热输运、晶格动力学、冲击压缩、路径积分分子动力学与粗粒化模拟。需从源码编译，构建需 CUDA capable GPU、CUDA toolkit 与兼容编译器；提供 CMake 构建与 AMD ROCm/HIP 支持，另有 CPU 版 NEP 实现与 LAMMPS 接口。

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

- 三个主程序：gpumd 模拟、nep 训练/预测、nesk 紧束缚模型
- 支持经验势与 NEP 神经演化势，含多 GPU 执行
- nep-data 仓库提供已发布的 NEP 模型与训练数据
- 提供 Colab 教程覆盖 NEP 构建到原子模拟全流程

## 适用场景

- 在 GPU 上做热输运与力学性质的分子动力学模拟
- 训练 NEP 机器学习势并用于原子模拟
- 用 NeSK 模型训练并预测电子能带

## 场景标签

 · 领域:计算材料学/科学计算

## 证据(README 行号)

> L7: GPUMD is a high-performance, general-purpose molecular dynamics package implemented on GPUs. It supports empirical i
> L15: |`gpumd`|Molecular dynamics simulations and static calculations with empirical or NEP models.|`run.in`, `model.xyz`
> L16: |`nep`|Training and prediction with NEP models.|`nep.in` and datasets such as `train.xyz`.|

## 星数曲线

```mermaid
xychart-beta
    title "brucefan1983/GPUMD 星数(近 15 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-14"]
    y-axis "stars" 863 --> 882
    line [864, 865, 867, 868, 869, 871, 872, 873, 874, 875, 876, 877, 879, 881, 881]
```

2026-11-15 864 → 2026-12-14 881（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `0f9e128ccd07` · [字段定义](../../DATASET.md)*
