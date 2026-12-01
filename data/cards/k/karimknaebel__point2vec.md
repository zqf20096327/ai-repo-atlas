# karimknaebel/point2vec

⭐ 102 · Python · MIT · 推送 2026-10-29 · [GitHub](https://github.com/karimknaebel/point2vec) · [官网](https://karimknaebel.github.io/point2vec/) · 组织维护

**点云自监督表征学习模型实现：预训练+分类/分割微调**

配套 GCPR 2023 论文的 point2vec 官方实现，基于 PyTorch 与 Lightning 在 ShapeNet 上自监督预训练点云表征，提供 ModelNet40/ScanObjectNN 分类、ShapeNetPart 部件分割、Few-Shot 分类的微调脚本。附带 Model Zoo 预训练与微调 checkpoint、Data2vec-pc 基线复现脚本及 PCA 表征可视化；使用 Weights & Biases 记录日志，复现论文精度需精确匹配 CUDA/cuDNN/Python 版本与 Volta GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 ShapeNet 预训练及分类/分割/Few-Shot 微调的完整脚本
- Model Zoo 提供预训练与微调 checkpoint 下载
- 附 Data2vec-pc 基线与从头训练对照脚本
- PCA 可视化学习到的点云表征

## 适用场景

- 复现论文的点云自监督预训练与下游评测结果
- 获取预训练 checkpoint 做点云分类或部件分割微调
- 研究点云 Transformer 表征的语义结构

## 场景标签

`模型训练` `微调` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: Self-Supervised Representation Learning on Point Clouds
> L40: |Classification fine-tuned|ModelNet40|**94.65** / **94.77** (OA / Voting)|A & B|checkpoint|

## 星数曲线

```mermaid
xychart-beta
    title "karimknaebel/point2vec 星数(近 2 点)"
    x-axis ["2026-10-29", "2026-12-01"]
    y-axis "stars" 101 --> 103
    line [102, 102]
```

2026-10-29 102 → 2026-12-01 102（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `bf7144d507d5` · [字段定义](../../DATASET.md)*
