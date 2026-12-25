# kornia/kornia

⭐ 12,572 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/kornia/kornia) · [官网](https://kornia.readthedocs.io) · 组织维护 · 中文 README

**基于 PyTorch 的可微分几何计算机视觉库**

Kornia 提供可微分图像处理与几何视觉算法，构建于 PyTorch 之上，可批量运行、自动微分并利用 GPU 加速。包含 1,200+ 公开算子：相机模型、对极几何、RANSAC 鲁棒估计、特征检测/描述/匹配（SIFT、DISK、LoFTR、LightGlue 等）、形态学操作与图像度量；AugmentationSequential 支持对图像、掩码、框和关键点施加同一变换并可逆。另提供预训练模型（人脸检测 YuNet、分割 SAM、分类 MobileViT 等），超过 1,000 个算子可导出 ONNX。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 1,200+ 可微分视觉算子，覆盖几何、特征、形态学与增强
- 批量最小求解器（7/8 点法、PnP、RANSAC）在设备上采样与评分
- AugmentationSequential 对图像/掩码/框/关键点同步变换并可逆
- 多数算子支持 torch.compile，1,000+ 算子可导出 ONNX

## 适用场景

- 训练管线中做可微分数据增强与图像变换
- 相机标定、位姿估计与立体视觉等几何视觉任务
- GPU 上批量特征检测与图像匹配
- 将视觉算子导出 ONNX 部署

## 场景标签

`图像视频处理` `人脸识别` `目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L21: **Kornia** is a differentiable computer vision library that provides a rich set of differentiable image processing 
> L83: Leverage pre-trained AI models optimized for a variety of vision tasks, all within the Kornia ecosystem.
> L96: |**Feature Detection**|- Detector (Harris, GFTT, Hessian, DoG, KeyNet, DISK and DeDoDe) - Descriptor (SIFT, HardNet

## 星数曲线

```mermaid
xychart-beta
    title "kornia/kornia 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 12393 --> 12588
    line [12409, 12412, 12445, 12452, 12457, 12487, 12498, 12503, 12511, 12516, 12518, 12527, 12542, 12547, 12544, 12549, 12548, 12553, 12557, 12561, 12565, 12566, 12568, 12572, 12571, 12570, 12572]
```

2026-11-26 12,409 → 2026-12-25 12,572（+163）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `07fb4aae6ef8` · [字段定义](../../DATASET.md)*
