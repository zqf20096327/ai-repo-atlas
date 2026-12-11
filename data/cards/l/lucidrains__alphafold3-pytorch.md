# lucidrains/alphafold3-pytorch

⭐ 1,701 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/lucidrains/alphafold3-pytorch) · 个人维护

**PyTorch 实现的 AlphaFold 3 蛋白质结构预测模型**

将 Google DeepMind 的 AlphaFold 3 论文以 PyTorch 复现的开源实现，覆盖从 PDB 数据下载、mmCIF 过滤、聚类到训练输入构建的完整数据流水线，支持分子级输入处理、置信度度量与样本排序，并提供含 GPU 依赖的 Dockerfile 用于训练与推理。面向希望自行训练、复现或研究该模型结构的科研人员与开发者；README 未提供官方预训练权重，使用者需自备数据集与算力。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AlphaFold 3 的 PyTorch 实现，支持分子级输入（Alphafold3Input）处理
- 提供 PDB 数据下载、过滤、聚类全流程脚本与预处理数据缓存下载
- 提供含 CUDA 基础镜像的 Dockerfile，支持 GPU 训练与推理
- 包含置信度度量、clash penalty 排序与样本排序逻辑

## 适用场景

- 复现 AlphaFold 3 的训练流程并自建 PDB 数据集
- 在自有蛋白质复合物数据上训练结构预测模型
- 研究论文中的注意力与扩散模块实现细节

## 场景标签

`科研工具` `模型训练` · 领域:学习与行业

## 证据(README 行号)

> L5: Implementation of Alphafold 3 in Pytorch
> L72: $ pip install alphafold3-pytorch
> L176: The included `Dockerfile` contains the required dependencies to run the package and to train/inference using PyTor

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/alphafold3-pytorch 星数(近 10 点)"
    x-axis ["2026-11-12", "2026-11-16", "2026-11-21", "2026-11-26", "2026-11-30", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 1697 --> 1703
    line [1700, 1702, 1700, 1699, 1698, 1699, 1700, 1699, 1701, 1701]
```

2026-11-12 1,700 → 2026-12-11 1,701（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `7907cf17b216` · [字段定义](../../DATASET.md)*
