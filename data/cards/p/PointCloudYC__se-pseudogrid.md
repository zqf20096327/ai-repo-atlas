# PointCloudYC/se-pseudogrid

⭐ 10 · Jupyter Notebook · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/PointCloudYC/se-pseudogrid) · 个人维护

**管道点云分类论文 SE-PseudoGrid 的官方 PyTorch 实现**

Automation in Construction 论文的官方实现仓库：基于 SENet 的 squeeze-and-excite 机制提出 SE-LAO 局部聚合算子，与 PseudoGrid 结合构建管道构件分类网络，在 Pipework 数据集（17 类）上训练与评估。提供 conda 环境配置、自定义 CUDA 算子编译脚本、训练与评估命令、Pipework 数据集下载与预处理 notebook，并给出基线对比结果表与预训练模型入口（标注 TOADD）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SE-LAO：将 squeeze-and-excite 机制泛化到 3D 点云局部聚合
- 提供 Pipework 数据集下载、预处理 notebook 与目录结构说明
- 含自定义 CUDA 算子编译脚本（sh init.sh）
- 提供基于 torch.distributed.launch 的训练与评估命令

## 适用场景

- 对 3D LiDAR 管道构件点云做 17 类分类
- 复现论文在 Pipework 基准上的实验结果
- 研究 squeeze-and-excite 机制在点云特征学习中的应用

## 场景标签

`模型训练` `目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L5: This repository is an official implementation of our new paper Automated Classification of Piping Components from 3D
> L7: In this study, we proposed **a novel local aggregation operator(LAO) based the squeeze-and-excite mechanism from the

## 星数曲线

```mermaid
xychart-beta
    title "PointCloudYC/se-pseudogrid 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-28"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-26 10 → 2026-12-28 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `39b268fa27c2` · [字段定义](../../DATASET.md)*
