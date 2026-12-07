# kornia/kornia

⭐ 12,518 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/kornia/kornia) · [官网](https://kornia.readthedocs.io) · 组织维护

**基于 PyTorch 的可微几何计算机视觉库**

Kornia 是构建在 PyTorch 之上的可微计算机视觉库，提供 1200+ 公开算子，覆盖图像处理、数据增强、特征检测与匹配、相机几何、位姿估计、光流与立体视觉等。核心机制包括批内逐样本参数、设备端 RANSAC 鲁棒估计、保持梯度的可微几何变换，以及可同时变换图像/掩码/框/关键点的 AugmentationSequential。算子支持 CPU/CUDA/MPS 与半精度，多数可编译导出 ONNX；也内置 YuNet、LoFTR、SAM 等预训练模型。通过 pip 安装，开发环境用 pixi 管理。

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

- 1,200+ 公开算子，覆盖几何视觉、特征匹配、增强与损失函数
- 可微几何：depth_to_3d、Lie 群等对深度/位姿/相机参数保持梯度
- 批式极小解算器与设备端 RANSAC 鲁棒估计
- 支持 CPU/CUDA/MPS 与 float16/bfloat16，1000+ 算子可导出 ONNX

## 适用场景

- 训练管线中做带标注的批量几何数据增强
- SLAM/机器人视觉中做相机标定、本质矩阵与 PnP 求解
- 特征检测描述与图像匹配（LoFTR、LightGlue、DISK 等）
- 把视觉算子编译导出为 ONNX 部署

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L21: **Kornia** is a differentiable computer vision library that provides a rich set of differentiable image processing 
> L29: - **Breadth.** 1,200+ public operators, most with no torchvision equivalent: camera models and
> L83: 3. **AI Models**

## 星数曲线

```mermaid
xychart-beta
    title "kornia/kornia 星数(近 26 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 11338 --> 12625
    line [11445, 12357, 12369, 12375, 12377, 12380, 12383, 12387, 12390, 12392, 12395, 12396, 12401, 12402, 12406, 12409, 12412, 12445, 12452, 12457, 12487, 12498, 12503, 12511, 12516, 12518]
```

2026-11-07 11,445 → 2026-12-07 12,518（+1,073）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `459f6296ccad` · [字段定义](../../DATASET.md)*
