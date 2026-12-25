# neuroneural/brainchop-core

⭐ 18 · C · MIT · 推送 2026-12-24 · [GitHub](https://github.com/neuroneural/brainchop-core) · [官网](https://brainchop.org) · 组织维护

**零依赖脑部 MRI 分割与颅骨剥离工具，可运行于桌面/集群/浏览器**

将四个 3D MeshNet 模型（mindgrab/mindmap/mindsnap/mindmap-fast）编译进自包含二进制，运行时不依赖 PyTorch、TensorFlow、tinygrad 或 CUDA Toolkit。提供 Python CLI/API、npm 浏览器端（WebGPU/WebGL2/WASM）、Homebrew 与独立原生安装包五种分发形态，输出写入原始输入体素网格，并在 NIfTI describ 字段记录模型与后端溯源。明确声明仅限研究与教育用途，未作为医疗器械获批。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四个模型编译为自包含二进制，运行时零 ML 依赖
- 支持 CUDA/Metal/HIP/OpenCL/多线程 CPU 后端并自动选择
- 提供 Python、CLI、npm（浏览器 WebGPU/WebGL2/WASM）多形态接口
- 输出 NIfTI 头部写入模型版本、SHA-256 与后端溯源信息

## 适用场景

- 对 3D T1w MRI 做皮质与皮层下结构分割
- 多模态影像（T2/FLAIR/CT/PET 等）的颅骨剥离与脑掩膜提取
- 在浏览器或笔记本上无需 ML 环境运行分割管线
- 需要跨机器可复现输出的纵向/多中心研究（FP32 CPU 路径）

## 场景标签

`目标检测` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L7:  Fast, zero-dependency 3D brain segmentation and skull stripping for desktops, HPC clusters, Python pipelines, and w
> L15: Powered by four embedded 3D MeshNet models with **no PyTorch, TensorFlow, tinygrad, CUDA Toolkit, or Python ML stac
> L20: - **Intended use:** Research and educational use; not cleared as a medical device for clinical diagnosis.

## 星数曲线

```mermaid
xychart-beta
    title "neuroneural/brainchop-core 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 3 --> 19
    line [4, 7, 10, 11, 12, 13, 16, 17, 18]
```

2026-12-03 4 → 2026-12-25 18（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `45ee6bbb36fe` · [字段定义](../../DATASET.md)*
