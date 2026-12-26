# neuroneural/brainchop-core

⭐ 18 · C · MIT · 推送 2026-12-25 · [GitHub](https://github.com/neuroneural/brainchop-core) · [官网](https://brainchop.org) · 组织维护

**神经影像脑分割与颅骨剥离工具，供桌面/集群/浏览器使用**

brainchop-core 提供 3D 脑部分割与颅骨剥离能力，内嵌五个编译好的 3D MeshNet 模型，运行时无需 PyTorch、TensorFlow、CUDA Toolkit 等 ML 依赖栈。以 PyPI、npm、Homebrew、独立二进制与源码编译五种方式分发，接口覆盖 CLI、Python API 与浏览器 JS API（WebGPU/WebGL2/WASM），并自动选择 CUDA/HIP/Metal/CPU 后端。README 声明仅用于研究与教学，未获临床诊断医疗器械许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五个内嵌 3D MeshNet 模型，编译进自包含二进制，无需单独下载权重
- 运行时零依赖：无需 PyTorch/TensorFlow/CUDA Toolkit/Python ML 栈
- 多端接口：CLI、Python API、npm 浏览器 JS（WebGPU+WebGL2+WASM）
- 自动选择 CUDA/HIP/Metal/CPU 后端，CPU 多线程兜底

## 适用场景

- 对 T1w MRI 做 18 类皮层与皮层下分割
- 对多模态影像（T1/T2/FLAIR/CT/PET 等）做颅骨剥离与脑掩膜
- 在浏览器中运行 WebGPU 分割推理
- 在无 Python ML 环境的桌面或 HPC 集群上运行分割流程

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L7:  Fast, zero-dependency 3D brain segmentation and skull stripping for desktops, HPC clusters, Python pipelines, and w
> L15: Powered by five embedded 3D MeshNet models with **no PyTorch, TensorFlow, tinygrad, CUDA Toolkit, or Python ML stac
> L120: # Default 18-class cortical & subcortical segmentation (mindmap)

## 星数曲线

```mermaid
xychart-beta
    title "neuroneural/brainchop-core 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 3 --> 19
    line [4, 7, 10, 11, 12, 13, 16, 17, 18, 18]
```

2026-12-03 4 → 2026-12-26 18（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `668533a919b0` · [字段定义](../../DATASET.md)*
