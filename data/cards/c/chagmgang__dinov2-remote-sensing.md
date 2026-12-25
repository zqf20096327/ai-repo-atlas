# chagmgang/dinov2-remote-sensing

⭐ 43 · Jupyter Notebook · 推送 2026-12-23 · [GitHub](https://github.com/chagmgang/dinov2-remote-sensing) · 个人维护

**遥感领域 DINOv2 自监督模型训练与评估复现库**

用 PyTorch 与 Hugging Face transformers 复现 DINO v2 并在遥感影像上预训练：基于 Million-AID 与 SkyScript 共约 617 万语料，提供 ViT-S/16、ViT-B/16、ViT-L/14 共 5 个预训练权重；通过 DeepSpeed ZeRO Stage 3 支持多卡训练；在 RESISC、EuroSAT 等 9 个场景分类数据集上以 linear probing 与 k-NN（k=20）评估。另提供图像检索、冻结特征分类、patch 匹配的 Python API、JSON CLI 与五个 MCP 工具，及特征可视化 notebook。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在约 617 万遥感影像语料上预训练的 5 个 ViT 权重（发布于 Hugging Face）
- DeepSpeed ZeRO Stage 3 多 GPU 训练接口
- 9 个遥感数据集上的 linear probing 与 k-NN 评估流程及结果表
- 图像检索/特征分类/patch 匹配的 CLI、MCP 工具与 notebook 示例

## 适用场景

- 获取遥感场景分类的预训练 backbone 做下游微调
- 以 k-NN/线性探测评估自监督特征质量
- 基于特征向量做遥感图像检索与匹配实验
- 通过 MCP 工具在 agent 中调用遥感视觉能力

## 场景标签

`模型训练` `微调` · 领域:训练与推理

## 证据(README 行号)

> L2: * Pytorch implementation and pretrained models for DINO v2 in remote sensing.
> L24: This project use the deepspeed interface for multi gpu training with DeepSpeed Zero Stage 3

## 星数曲线

```mermaid
xychart-beta
    title "chagmgang/dinov2-remote-sensing 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 42 --> 44
    line [43, 43]
```

2026-12-24 43 → 2026-12-25 43（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `c8555ab3b856` · [字段定义](../../DATASET.md)*
