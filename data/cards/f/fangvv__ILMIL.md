# fangvv/ILMIL

⭐ 17 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/fangvv/ILMIL) · [官网](https://fangvv.github.io/ILMIL/) · 组织维护 · 中文 README

**目标检测增量学习的知识蒸馏论文代码，面向科研复现**

论文《基于知识蒸馏的目标检测模型增量深度学习方法》(ILMIL) 的配套源码，基于 VGG16 骨干的 Faster R-CNN 实现。包含四个实验目录：无蒸馏微调基线、MFRRK 中间层特征蒸馏核心方法、全阶段特征蒸馏扩展、L1 范数通道剪枝及剪枝+蒸馏组合。使用 PASCAL VOC 2007 格式数据，依赖 PyTorch 与 CUDA GPU 训练，提供 Soft-NMS 集成推理与困难样本挖掘脚本。需手动修改 config.py 中硬编码的 Linux 路径，经 pip 安装依赖后以命令行脚本运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MFRRK 多中间层蒸馏损失（RPN/RCN 特征 L2 蒸馏 + 分类分数蒸馏）
- L1 范数通道剪枝与蒸馏组合的压缩工作流
- 提供基线/扩展/剪枝/集成推理等 4 类实验脚本
- 基于 simple-faster-rcnn-pytorch 构建

## 适用场景

- 复现论文中的目标检测增量学习实验
- 在边缘设备场景研究剪枝与知识蒸馏结合的模型压缩
- 以 VGG16 Faster R-CNN 为基础做增量学习消融实验

## 场景标签

`目标检测` `科研工具` `模型量化` · 领域:学习与行业

## 证据(README 行号)

> L5: This is the source code for our paper: **基于知识蒸馏的目标检测模型增量深度学习方法 (Incremental Learning Method based on Knowledge Disti
> L15: - PyTorch >= 1.0
> L55: Implements the core **ILMIL** method with **MFRRK** (Multi-layer Feature map RPN and RCN Knowledge) distillation lo

## 星数曲线

```mermaid
xychart-beta
    title "fangvv/ILMIL 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-02 17 → 2027-01-01 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `d89e14509480` · [字段定义](../../DATASET.md)*
