# lucidrains/x-clip

⭐ 727 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/lucidrains/x-clip) · 个人维护

**面向研究者的 CLIP 对比学习模型实现库**

以 PyTorch 实现的 CLIP（图文对比学习）模型库，提供完整训练与嵌入计算代码，并集成多篇论文的实验性改进：DeCLIP 多视图对比损失、五种可选附加损失项、Plato's Key 可学习旋转缩放对齐、多种距离函数（含双曲测地线）以及自定义视觉自监督模块。支持外部替换图像/文本编码器，附带基于 HuggingFace accelerate 的 CLIPTrainer。面向需要实现或实验 CLIP 变体的研究者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLIP 的 PyTorch 实现，支持外部图像/文本编码器替换
- 支持 DeCLIP 多视图对比损失与 5 种可选附加损失项
- 提供包括双曲测地线在内的多种距离函数
- CLIPTrainer 基于 HuggingFace accelerate，自适应调整编码器学习率

## 适用场景

- 训练自己的图文对比学习模型
- 实验不同 CLIP 论文中的改进损失
- 用自定义自监督视觉模块做对比学习实验

## 场景标签

`多模态` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L7: A concise but complete implementation of CLIP with various experimental improvements from recent papers
> L48: This repository also supports multiview contrastive learning loss, as proposed in DeCLIP. Pass in augmented text an

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/x-clip 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-29", "2026-12-19"]
    y-axis "stars" 725 --> 728
    line [727, 726, 727, 727]
```

2026-11-20 727 → 2026-12-19 727（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `7ccde3e48ca4` · [字段定义](../../DATASET.md)*
