# AAitorG/napari-DINOSim

⭐ 31 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/AAitorG/napari-DINOSim) · 个人维护

**面向生物图像的 napari 插件：零样本分割显微图像**

napari 插件，基于预训练 DINOv2 视觉 Transformer 的嵌入计算 patch 相似度图，生成零样本图像分割掩码；用户在图像上选取参考点后，插件据此对未见过的目标进行分割，无需训练。提供图形界面（napari 菜单内调用）与示例 notebook 的编程用法，支持嵌入与参考点的加载/保存。运行时在 CUDA 不可用时自动回退到 CPU 或 Apple MPS。代码以 MIT 许可分发，方法基于已发表论文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 利用预训练 DINOv2 嵌入计算相似度图生成分割掩码
- 零样本分割：选取参考点即生成掩码，无需训练
- 提供 GUI 与 notebook 编程两种使用方式，支持嵌入保存/加载
- CUDA 不可用时自动回退 CPU 或 Apple MPS

## 适用场景

- 对显微图像中的目标做零样本分割
- 在复杂生物图像数据集中检测未见过的对象
- 通过 notebook 以编程方式管理嵌入与参考点

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L12: A [napari] plugin for zero-shot image segmentation using DINOv2 vision transformers.
> L16: `napari-DINOSim` enables zero-shot image segmentation by selecting reference points on an image. The plugin leverag

## 星数曲线

```mermaid
xychart-beta
    title "AAitorG/napari-DINOSim 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-11-26", "2026-12-20"]
    y-axis "stars" 29 --> 32
    line [30, 31, 31]
```

2026-11-21 30 → 2026-12-20 31（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `6cbcaeb7bee2` · [字段定义](../../DATASET.md)*
