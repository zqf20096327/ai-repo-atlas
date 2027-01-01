# VIAME/VIAME

⭐ 352 · Python · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/VIAME/VIAME) · [官网](http://www.viametoolkit.org/) · 组织维护

**面向海洋/生态研究者的计算机视觉检测跟踪标注工具包**

VIAME 是一个计算机视觉应用，提供目标检测、目标跟踪、数据标注、多相机处理、尺寸测量、图像增强、快速模型生成、基于查询的检索、拼接与算法评估等功能，最初面向海洋物种分析，现可作为通用计算机视觉工具包使用。机制上以流水线框架连接 C++/Python 节点运行多种算法，并提供桌面 GUI（DIVE）、Web 平台、Python 包与命令行工具多种使用形态。限制包括：macOS 仅支持 Web/独立标注工具而非完整桌面版，完整安装需最多 8GB 磁盘空间。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 桌面、Web、CLI、Python 包多种使用形态
- 流水线框架连接 C++/Python 节点并集成多种算法
- 提供预训练模型下载与插件构建选项（PyTorch/ONNX/TensorRT/TensorFlow 等）
- 开源标注存档与 Web 平台 viame.kitware.com

## 适用场景

- 标注视频/图像并训练自定义目标检测模型
- 对海洋物种等影像做检测跟踪与尺寸测量
- 搭建本地 Web 标注平台管理多相机影像
- 以命令行流水线批量运行检测算法

## 场景标签

`目标检测` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: VIAME is a computer vision application designed for do-it-yourself artificial intelligence
> L11: integrated into both desktop and web user interfaces for deployments in different environments,

## 星数曲线

```mermaid
xychart-beta
    title "VIAME/VIAME 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-15", "2026-12-17", "2026-12-22", "2026-12-31", "2027-01-01"]
    y-axis "stars" 344 --> 353
    line [345, 346, 347, 348, 349, 350, 351, 352, 352]
```

2026-12-03 345 → 2027-01-01 352（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `874a5df03b5e` · [字段定义](../../DATASET.md)*
