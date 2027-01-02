# ViTAE-Transformer/MTP

⭐ 253 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/ViTAE-Transformer/MTP) · 组织维护 · 中文 README

**遥感基础模型 MTP 论文官方代码库：多任务预训练与下游微调**

论文 MTP（IEEE JSTARS'24）的官方实现仓库，提出通过共享编码器加任务特定解码器在 SAMRS 数据集上进行多任务监督预训练（语义分割、实例分割、旋转目标检测），支持 CNN 与 Vision Transformer（超 3 亿参数）骨干。提供预训练与微调权重下载（Baidu/OneDrive）、环境配置表（OpenMMLab 系列）、数据格式转换脚本及基于 SLURM 的预训练与多任务微调命令。面向遥感研究场景，训练示例依赖 SLURM 集群。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 共享编码器 + 任务特定解码器的多任务预训练范式
- 提供 ViT-B/L+RVSA 与 InternImage-XL 等骨干的预训练与微调权重下载
- 覆盖场景分类、水平/旋转目标检测、语义分割、变化检测五类下游任务
- 提供 SAMRS 数据格式转换脚本与 SLURM 训练配置

## 适用场景

- 复现 MTP 论文的多任务预训练实验
- 下载预训练权重微调遥感下游任务
- 获取 SAMRS 相关数据集的转换脚本

## 场景标签

`目标检测` `模型训练` `微调` · 领域:感知与多模态

## 证据(README 行号)

> L94: This is the official repository of the paper: MTP: Advancing Remote Sensing Foundation Model via Multi-Task Pretrai
> L102: In this study, we explore the Multi-Task Pretraining (MTP) paradigm for RS foundation models. Using a shared encod
> L221: We conduct the MTP with SLURM. This is an example of pretraining ViT-L + RVSA:

## 星数曲线

```mermaid
xychart-beta
    title "ViTAE-Transformer/MTP 星数(近 3 点)"
    x-axis ["2026-12-23", "2026-12-31", "2027-01-02"]
    y-axis "stars" 251 --> 254
    line [252, 253, 253]
```

2026-12-23 252 → 2027-01-02 253（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `d6c4a61c706e` · [字段定义](../../DATASET.md)*
