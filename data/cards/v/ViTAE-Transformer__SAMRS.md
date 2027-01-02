# ViTAE-Transformer/SAMRS

⭐ 384 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/ViTAE-Transformer/SAMRS) · 组织维护 · 中文 README

**基于 SAM 生成的遥感分割数据集 SAMRS（NeurIPS'23）**

NeurIPS 2023 Datasets and Benchmarks Track 论文的官方仓库：利用 SAM 与已有遥感目标检测数据集，构建生成大规模遥感分割数据集 SAMRS 的流程，产出 105,090 张图像，标注含类别、位置与实例信息，可用于语义分割、实例分割与目标检测。仓库提供数据集生成代码、预训练与微调代码，以及数据集统计与掩码可视化分析，数据集可经网盘下载；数据集与模型检查点限研究用途（MITNC-1.0 / research-only）。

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

- 利用 SAM 从遥感检测数据集自动生成大规模分割标注的流程
- 105,090 张图像，规模超已有高分辨率遥感分割数据集一个数量级
- 标注同时支持语义分割、实例分割与目标检测任务
- 提供数据集生成、预训练与微调代码及统计分析

## 适用场景

- 为遥感大模型预训练获取大规模分割数据
- 在 SAMRS 上预训练后迁移到其他遥感分割数据集微调
- 复现论文中的数据集生成流程

## 场景标签

 · 领域:遥感/计算机视觉数据集

## 证据(README 行号)

> L63:  In this study, we leverage SAM and existing RS object detection datasets to develop an efficient pipeline for gene
> L65: # Usage
> L111: Di Wang's original code and documentation are licensed under MITNC-1.0. The research-only restriction remains in p

## 星数曲线

```mermaid
xychart-beta
    title "ViTAE-Transformer/SAMRS 星数(近 3 点)"
    x-axis ["2026-12-23", "2026-12-31", "2027-01-02"]
    y-axis "stars" 382 --> 385
    line [383, 384, 384]
```

2026-12-23 383 → 2027-01-02 384（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `507b7bf2593e` · [字段定义](../../DATASET.md)*
