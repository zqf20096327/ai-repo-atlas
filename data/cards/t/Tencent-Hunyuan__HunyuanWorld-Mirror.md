# Tencent-Hunyuan/HunyuanWorld-Mirror

⭐ 1,256 · Python · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/Tencent-Hunyuan/HunyuanWorld-Mirror) · [官网](https://3d-models.hunyuan.tencent.com/world/) · 组织维护 · 中文 README

**前馈式 3D 重建模型：多输入先验单次前向生成多种 3D 表示**

腾讯混元发布的通用前馈 3D 重建模型，单次前向同时输出点云、多视图深度、相机参数、表面法线与 3D Gaussians，并支持将内参、相机位姿、深度等先验以多模态提示方式嵌入模型。提供推理代码、预训练权重、Gradio 本地与在线 Demo、训练与评测代码，支持将结果导出为 COLMAP 格式及 3DGS 后优化，面向研究与应用场景。安装需 CUDA 12.4，可选后优化依赖 gsplat。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单次前向同时生成点云、深度、法线、相机参数与 3D Gaussians
- 多模态先验提示机制：内参、位姿、深度任一子集可嵌入推理
- 支持 3DGS 后优化与 COLMAP 格式导出
- 开放推理、训练、评测代码与模型权重

## 适用场景

- 从多视图图像重建场景点云与几何
- 给定深度或位姿先验提升重建精度
- 3D Gaussians 新视图渲染
- 复现论文中 3D 感知任务的评测与训练

## 场景标签

 · 领域:计算机视觉/3D 重建

## 证据(README 行号)

> L6: HunyuanWorld-Mirror is a versatile feed-forward model for comprehensive 3D geometric prediction. It integrates diver
> L34: **(2) Universal Geometric Prediction**: A unified architecture capable of handling
> L35: the full spectrum of 3D reconstruction tasks from camera and depth estimation to point map regression, surface norm

## 星数曲线

```mermaid
xychart-beta
    title "Tencent-Hunyuan/HunyuanWorld-Mirror 星数(近 12 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-31", "2027-01-01"]
    y-axis "stars" 1237 --> 1257
    line [1238, 1240, 1242, 1243, 1246, 1247, 1250, 1251, 1252, 1253, 1256, 1256]
```

2026-12-02 1,238 → 2027-01-01 1,256（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `de60babb2f29` · [字段定义](../../DATASET.md)*
