# hli1221/imagefusion_densefuse

⭐ 310 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/hli1221/imagefusion_densefuse) · 个人维护

**红外与可见光图像融合的深度学习模型实现**

DenseFuse 论文的 TensorFlow 实现，面向红外与可见光图像融合任务：编码网络由卷积层与 dense block 组成，通过加法或 l1-norm 融合策略合并特征，再由解码器重建融合图像。训练使用 MS-COCO 2014（80000 张图，缩放至 256×256 并转灰度），学习率 1×10^-4。运行入口在 main.py，论文所用评价指标由 MatLab 实现于 analysis_MatLab 目录，另有 PyTorch 版本供参考。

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

- 编码网络结合卷积层与 dense block 提取特征
- 提供 addition 与 l1-norm 两种融合策略
- 基于 MS-COCO 2014 训练，入口脚本为 main.py
- 论文评价指标以 MatLab 实现并随仓库提供

## 适用场景

- 对红外与可见光图像做融合处理
- 复现论文中的融合实验与评价指标
- 基于该架构研究图像融合方法

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L17: In this paper, we present a novel deep learning architecture for infrared and visible images fusion problem.
> L12: In 'main.py' file, you will find how to run these codes.

## 星数曲线

```mermaid
xychart-beta
    title "hli1221/imagefusion_densefuse 星数(近 3 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 308 --> 311
    line [309, 310, 310]
```

2026-12-23 309 → 2026-12-26 310（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `09aa384e005c` · [字段定义](../../DATASET.md)*
