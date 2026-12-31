# fangvv/EdgeDI

⭐ 19 · Python · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/fangvv/EdgeDI) · [官网](https://fangvv.github.io/EdgeDI/) · 个人维护 · 中文 README

**为工业物联网设备集群提供分区式分布式 DNN 推理的研究代码**

论文《Joint Architecture Design and Workload Partitioning for DNN Inference on Industrial IoT Clusters》的源码实现。EdgeDI 基于 PyTorch 构建，包含两个核心机制：（1）基于 L1 范数通道剪枝的模型压缩，结合 SE 式特征增强模块恢复精度；（2）自适应工作负载划分器，依据设备算力、链路带宽与 FLOPs-时延线性模型对特征图做贪心一维划分。在 NEU-CLS 缺陷分类任务上以 VGG/ResNet 为目标模型，于异构树莓派集群评估。依赖 Python 3.7+ 与 torchstat 等库，需自行准备数据集与预训练权重。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- L1 范数驱动的迭代通道剪枝，带精度下限停止条件
- 贪心一维工作负载划分器，按算力与带宽平衡各设备时延
- 块边界插入 SE 式特征增强模块，剪枝后恢复精度
- 提供训练、测试、时延与内存 profiling 脚本

## 适用场景

- 在树莓派等资源受限设备集群上分布式运行 DNN 推理
- 复现论文中的模型压缩与工作负载划分实验
- 在工业缺陷分类任务上做边缘侧推理研究

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: This is the source code for our paper: **Joint Architecture Design and Workload Partitioning for DNN Inference on In
> L7: The advent of Deep Neural Networks (DNNs) has empowered numerous computer-vision applications. Due to the high compu
> L11: This work has been published by ACM Transactions on Internet Technology (ACM ToIT). Click here for our paper online

## 星数曲线

```mermaid
xychart-beta
    title "fangvv/EdgeDI 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-22", "2026-12-31"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-12-01 18 → 2026-12-31 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `a902e2a8485d` · [字段定义](../../DATASET.md)*
