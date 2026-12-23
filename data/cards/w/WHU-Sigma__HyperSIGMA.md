# WHU-Sigma/HyperSIGMA

⭐ 401 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/WHU-Sigma/HyperSIGMA) · 组织维护 · 中文 README

**高光谱遥感影像解译基础模型：预训练权重与多任务微调代码**

武汉大学团队发布的高光谱影像（HSI）基础模型官方仓库，基于稀疏采样注意力（SSA）机制与光谱增强模块构建空间-光谱双 ViT 主干，提供 ViT-B/L/H 三档预训练权重及 7 项下游任务（分类、目标/异常检测、变化检测、光谱解混、去噪、超分辨率、多光谱变化检测）的微调脚本。预训练使用 SLURM 集群提交，权重经 Hugging Face 与百度网盘分发，配套自建 HyperGlobal-450K 预训练数据集。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 空间与光谱双 MAE 主干（ViT-B/L/H 三档权重）
- 稀疏采样注意力（SSA）机制
- 覆盖 7 项高/低层级 HSI 任务的微调脚本
- 自建 HyperGlobal-450K 预训练数据集（超 2000 万张三波段图像）

## 适用场景

- 对高光谱遥感影像做分类、检测、变化检测等下游任务微调
- 下载预训练权重用于自己的遥感研究
- 复现论文中的预训练与微调实验

## 场景标签

`图像视频处理` `目标检测` `微调` `模型训练` · 领域:感知与多模态

## 证据(README 行号)

> L74: **HyperSIGMA** is the first billion-level foundation model specifically designed for HSI interpretation. To tackle 
> L83: Extensive experiments on various high-level and low-level HSI tasks demonstrate HyperSIGMA’s versatility and superi
> L92: To train the foundational model, we collected hyperspectral remote sensing image samples from around the globe, con

## 星数曲线

```mermaid
xychart-beta
    title "WHU-Sigma/HyperSIGMA 星数(近 7 点)"
    x-axis ["2026-11-24", "2026-11-27", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-18", "2026-12-23"]
    y-axis "stars" 395 --> 402
    line [396, 397, 398, 399, 400, 401, 401]
```

2026-11-24 396 → 2026-12-23 401（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `6f854c30a2cd` · [字段定义](../../DATASET.md)*
