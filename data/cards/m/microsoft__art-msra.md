# microsoft/art-msra

⭐ 382 · Jupyter Notebook · MIT · 推送 2026-12-22 · [GitHub](https://github.com/microsoft/art-msra) · 组织维护

**多图层透明图像生成模型 ART 的官方论文仓库**

微软 MSRA 的 CVPR 2025 论文 ART 官方仓库：基于全局文本提示与匿名区域布局（无逐层标注的边界框，可由 LLM 预测或用户手动指定）生成由多个 RGBA 图层构成的多层透明图像。原特性包含仅需单一全局描述、支持生成 50+ 图层。2025/07/23 仓库维护者声明因训练数据来源问题已移除模型权重、推理与训练代码及所有下载链接，当前无任何可运行或复现途径，仓库现以论文与安全维护说明形式存在。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 生成多层 RGBA 透明图像，仅需单一全局文本提示与匿名区域布局
- 匿名区域布局可由 LLM 预测或用户手动指定
- 2025/07/23 起模型权重与推理/训练代码均已移除
- README 附带 PyTorch>=2.6 与 safetensors 的安全加载说明

## 适用场景

- 查阅 ART 论文对应的官方实现说明
- 了解匿名区域布局的多图层生成方法设计

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L5:  This repository supports generating multi-layer transparent images (constructed with multiple RGBA image layers) ba
> L14: This repository previously contained code and pretrained model weights for generating multi-layer transparent image
> L19: - No runnable or usable code for inference or training is provided.

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/art-msra 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-23"]
    y-axis "stars" 379 --> 383
    line [381, 380, 381, 382, 382]
```

2026-11-24 381 → 2026-12-23 382（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `7b4c9b10a45d` · [字段定义](../../DATASET.md)*
