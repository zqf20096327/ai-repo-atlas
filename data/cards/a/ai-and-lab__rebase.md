# ai-and-lab/rebase

⭐ 18 · Python · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/ai-and-lab/rebase) · 组织维护

**研究者免训练上下文分割的官方实现：单参考图分割同类目标**

论文 REBASE 的官方实现，属 training-free 的 in-context segmentation 方法：给定一张参考图及其二值掩码，即可在查询图中分割同类目标，无需梯度更新或逐目标适配。核心机制为参考-背景子空间消除（背景基 SVD + 正交投影），基于冻结 DINOv2 特征与 SAM。支持在 ISIC、Chest X-Ray、FSS-1000、PASCAL-Part、PACO-Part 五个基准上评测，输出 mIoU/FB-IoU 与逐类 IoU。数据加载器沿用 INSID3 与 Matcher 的准备流程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- training-free：单参考图+掩码即可分割，无梯度更新
- 背景基 SVD 与正交投影的子空间消除机制
- 5 个基准评测脚本，输出 metrics.json 指标
- DINOv2 ViT-L/14 权重经 torch.hub 自动下载

## 适用场景

- 在医学影像（ISIC、胸片）上复现 1-shot 分割评测
- 只有一张标注参考图时对新类别做免训练分割
- 作为 training-free 方法与 PerSAM/Matcher 等基线对比

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L12: Training-free in-context segmentation. A single reference image and its binary mask are sufficient to segment the s
> L63: python eval.py --benchmark isic   # ISIC 2018

## 星数曲线

```mermaid
xychart-beta
    title "ai-and-lab/rebase 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-16", "2026-12-28", "2026-12-29"]
    y-axis "stars" 14 --> 19
    line [15, 16, 17, 18, 18]
```

2026-11-30 15 → 2026-12-29 18（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `024132727d12` · [字段定义](../../DATASET.md)*
