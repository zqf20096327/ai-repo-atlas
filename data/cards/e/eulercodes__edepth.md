# eulercodes/edepth

⭐ 42 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/eulercodes/edepth) · 个人维护

**单目深度估计 PyTorch 库：DINOv2+DPT，输出相对/米制深度**

edepth 是一个 PyTorch 单目深度估计代码库：DINOv2 视觉 transformer 提供特征，DPT 解码器生成全分辨率深度图。同一代码库支持两种模型：relative（仿射不变视差，scale-shift-invariant 损失 + 梯度匹配）与 metric（以米为单位的深度，SiLog 损失）。附带 CLI（训练/预测/点云/法线/导出/基准测试）、Python API、ONNX 导出与量化选项。当前为 2.0 重写版本，尚无预训练权重与精度数据发布，测试在 CPU 上用合成数据覆盖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- relative（仿射不变视差）与 metric（米制深度）双模式训练
- 任意输入分辨率运行，输出匹配输入尺寸
- 从 metric 深度生成带色 .ply 点云与表面法线图
- ONNX 导出与 fp16/int8 量化导出选项

## 适用场景

- 从单张 RGB 图像估计深度图
- 在 KITTI/NYU 布局数据集上训练自己的深度模型
- 将深度模型导出 ONNX 供边缘设备部署
- 从 metric 深度生成点云与法线图

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L8: **edepth** estimates depth from a single RGB image. A DINOv2 vision transformer
> L10: into a full-resolution depth map. One codebase trains two kinds of model:
> L14: |`relative`|affine-invariant **disparity** (scale and shift unknown)|scale-shift-invariant loss + gradient matching

## 星数曲线

```mermaid
xychart-beta
    title "eulercodes/edepth 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-21"]
    y-axis "stars" 41 --> 43
    line [42, 42]
```

2026-12-16 42 → 2026-12-21 42（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `54c46b3c8ac7` · [字段定义](../../DATASET.md)*
