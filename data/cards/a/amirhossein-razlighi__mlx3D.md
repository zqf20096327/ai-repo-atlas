# amirhossein-razlighi/mlx3D

⭐ 49 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/amirhossein-razlighi/mlx3D) · [官网](https://amirhossein-razlighi.github.io/mlx3D/) · 个人维护

**Apple Silicon 上的可微 3D 视觉库：NeRF 与 3DGS**

基于 MLX 构建、运行于 Apple GPU 的 3D 计算机视觉库，将 PyTorch3D 式工作流带到 Mac 上：提供批量 Meshes/Pointclouds 数据结构、OpenCV/COLMAP 约定相机、可微渲染、NeRF 与采用自定义 Metal 内核的 3D Gaussian Splatting。附带 mlx3d-capture 命令把照片或手机视频经 SfM 与训练生成 splat，mlx3d-view 提供浏览器交互查看，并集成 Depth Anything 3 做前馈深度与位姿预测。要求 Apple Silicon Mac 与 Python ≥ 3.11。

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

- 3DGS 参考实现翻译为 Metal 内核，720p/100k Gaussians 前向约 30 FPS
- mlx3d-capture 一条命令从照片/视频到可断点续训的 splat（含 COLMAP-free SfM）
- Depth Anything 3 前馈输出逐视图深度、置信度、内参与位姿
- 批量 Meshes/Pointclouds、可微光栅化、chamfer 距离等网格损失

## 适用场景

- 在 Mac 上训练和渲染 3D Gaussian Splatting 场景
- 从照片或手机视频重建三维 splat
- 做可微渲染与网格优化的研究实验
- 对一组照片做前馈深度与相机位姿预测

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L9: **Differentiable 3D computer vision on Apple Silicon, built on MLX.**
> L11: MLX3D brings the PyTorch3D workflow to Macs: batched 3D data structures, cameras, differentiable rendering, and mod
> L22: - **Gaussian Splatting** — a Metal translation of the reference CUDA rasterizer (tile-based forward & backward kern

## 星数曲线

```mermaid
xychart-beta
    title "amirhossein-razlighi/mlx3D 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-04", "2026-12-12", "2026-12-17", "2026-12-26"]
    y-axis "stars" 42 --> 50
    line [43, 45, 46, 48, 49, 49]
```

2026-11-27 43 → 2026-12-26 49（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `9532e213e8c7` · [字段定义](../../DATASET.md)*
