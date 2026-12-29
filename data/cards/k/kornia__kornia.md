# kornia/kornia

⭐ 12,581 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/kornia/kornia) · [官网](https://kornia.readthedocs.io) · 组织维护

**面向空间 AI 开发者的可微分几何计算机视觉 PyTorch 库**

基于 PyTorch 构建的可微分计算机视觉库，提供 1200+ 公开算子，覆盖相机模型与对极几何、RANSAC 鲁棒估计、特征检测/描述/匹配（LoFTR、LightGlue、DISK 等）、边缘检测、形态学、图像增广等；增广可同时对图像、掩码、框与关键点施加并可逆。算子支持 CPU/CUDA/MPS 与 float16/bfloat16，多数可在 torch.compile 下运行，1000+ 算子可导出 ONNX。经 pip 安装，志愿者社区维护。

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

- 1200+ 可微分算子，含批量最小求解器与 RANSAC（在设备上采样评分）
- 内置预训练视觉模型：YuNet 人脸检测、SAM 分割、LoFTR/LightGlue 匹配
- 支持 CPU/CUDA/MPS 与 float16/bfloat16，1000+ 算子导出 ONNX
- AugmentationSequential 对图像/掩码/框/关键点联合变换并支持逆变换

## 适用场景

- 深度学习训练管线中的批量图像增广与几何变换
- SLAM/机器人视觉中的相机标定、位姿估计与特征匹配
- 需要 GPU 加速的批量图像处理与鲁棒几何估计
- 将视觉算子导出 ONNX 用于部署

## 场景标签

`图像视频处理` `目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L21: **Kornia** is a differentiable computer vision library that provides a rich set of differentiable image processing 
> L29: - **Breadth.** 1,200+ public operators, most with no torchvision equivalent: camera models and
> L82: 3. **AI Models**

## 星数曲线

```mermaid
xychart-beta
    title "kornia/kornia 星数(近 27 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 12445 --> 12593
    line [12457, 12487, 12498, 12503, 12511, 12516, 12518, 12527, 12542, 12547, 12544, 12549, 12548, 12553, 12557, 12561, 12565, 12566, 12568, 12572, 12571, 12570, 12572, 12574, 12578, 12581, 12581]
```

2026-11-30 12,457 → 2026-12-29 12,581（+124）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `127234d62882` · [字段定义](../../DATASET.md)*
