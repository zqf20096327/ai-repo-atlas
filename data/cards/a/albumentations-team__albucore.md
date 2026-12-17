# albumentations-team/albucore

⭐ 121 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/albumentations-team/albucore) · 组织维护

**为 Albumentations 提供优化图像处理原子函数的 Python 库**

面向计算机视觉的图像处理函数库，提供算术、逐元素数学、归一化、统计、LUT、几何/空间变换、类型转换等原子操作函数。核心机制是按输入 dtype、尺寸、布局与通道数，将每个操作路由到经基准测试选择的 NumPy、OpenCV、NumKong、StringZilla 或 CPU PyTorch 实现。要求 Python 3.11+，通过 pip 安装，支持 headless/gui/contrib 等 OpenCV extra 组合。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按 dtype/尺寸/布局/通道数基准选路的操作路由机制
- 图像路由支持 uint8、float16、float32（不支持 float64）
- 提供 3D 体数据的 warp_affine3d、remap3d 等体积操作
- 支持 NumPy channel-last 与 CPU Torch CHW/NCHW 等布局

## 适用场景

- 为图像增强流水线提供底层图像处理函数
- 在数据增强前对图像做归一化与统计计算
- 对 3D 医学影像等体数据做仿射与重采样变换

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L7: Albucore is a library of optimized atomic functions designed for efficient image processing. These functions serve a
> L24: Image processing operations can be implemented in several ways, with performance depending on dtype, size, layout, 

## 星数曲线

```mermaid
xychart-beta
    title "albumentations-team/albucore 星数(近 5 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-22", "2026-12-12", "2026-12-17"]
    y-axis "stars" 120 --> 125
    line [124, 123, 122, 121, 121]
```

2026-11-18 124 → 2026-12-17 121（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `fbb65bceaa70` · [字段定义](../../DATASET.md)*
