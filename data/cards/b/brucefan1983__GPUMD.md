# brucefan1983/GPUMD

⭐ 877 · Cuda · 推送 2026-12-04 · [GitHub](https://github.com/brucefan1983/GPUMD) · [官网](https://gpumd.org/dev) · 组织维护 · 中文 README

**GPU 上的分子动力学模拟软件包，供科研人员模拟材料性质**

基于 GPU 实现的通用分子动力学软件包，包含三个主程序：gpumd 执行经验势或 NEP 模型的分子动力学与静态计算，nep 用于 NEP 模型训练与预测，nesk 训练 NeSK 紧束缚模型并预测电子能带。应用涵盖热输运、热力学与力学性质、晶格动力学、冲击压缩、路径积分分子动力学和粗粒化模拟。需从源码编译，NVIDIA/CUDA 版本要求支持 CUDA 的 NVIDIA GPU 与相应工具链，CMake 构建可支持 AMD GPU（ROCm/HIP）。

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

- 支持经验原子间势与神经演化势（NEP）模型
- nep 程序提供 NEP 模型训练与预测
- nesk 程序支持 NeSK 紧束缚模型训练与能带预测
- 提供 Colab 教程与 nep-data 模型/数据集仓库

## 适用场景

- 模拟材料的热输运与晶格动力学性质
- 训练 NEP 机器学习势并用于原子模拟
- 预测电子能带（NeSK 模型）
- 在 Google Colab 上运行 NEP 构建与模拟工作流

## 场景标签

`科研工具` `模型训练` · 领域:学习与行业

## 证据(README 行号)

> L7: GPUMD is a high-performance, general-purpose molecular dynamics package implemented on GPUs. It supports empirical i
> L15: |`gpumd`|Molecular dynamics simulations and static calculations with empirical or NEP models.|`run.in`, `model.xyz`
> L16: |`nep`|Training and prediction with NEP models.|`nep.in` and datasets such as `train.xyz`.|

## 星数曲线

```mermaid
xychart-beta
    title "brucefan1983/GPUMD 星数(近 16 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 857 --> 878
    line [862, 858, 863, 864, 865, 867, 868, 869, 871, 872, 873, 874, 875, 876, 877, 877]
```

2026-11-02 862 → 2026-12-05 877（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `337fc8f15c96` · [字段定义](../../DATASET.md)*
