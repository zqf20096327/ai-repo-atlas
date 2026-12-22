# kleinicke/fastforks

⭐ 70 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/kleinicke/fastforks) · [官网](https://fastforks.dev) · 个人维护

**视觉模型加速推理库：同一 API 更快输出原始模型结果**

将已发表的视觉模型以更快的实现重新打包，通过统一 API 按 id 加载模型并获得与原网络一致的输出。每个模型有两种后端：plain PyTorch 的 portable 后端（CPU/NVIDIA CUDA/Apple MPS 验证）与自带 CUDA/Metal 内核的 kernels 后端，auto 模式在硬件满足时优先 kernels。覆盖 21 类任务（立体匹配、深度、分割、检测、OCR、跟踪、插值等），提供 pip 安装、CLI 基准测试、ComfyUI 节点包，以及非商用权重的下载开关。要求 Python>=3.11、PyTorch>=2.8。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 API 按 id 加载模型，输出与原网络一致且更快
- portable/kernels 双后端，kernels 在 sm_80+ NVIDIA GPU 与 Apple silicon 运行
- ComfyUI 节点包，每任务一个节点并自动下载权重
- 商用许可标志与 FASTFORKS_NONCOMMERCIAL 开关控制非商用权重下载

## 适用场景

- 为视觉管线接入深度估计、分割、检测等任务并获得加速推理
- 在 ComfyUI 工作流中使用这些模型节点
- 按商用许可标志筛选可用于商业产品的模型

## 场景标签

`图像视频处理` `目标检测` `OCR` `推理引擎` · 领域:感知与多模态

## 证据(README 行号)

> L3: Faster versions of published vision models behind one API: stereo matching, monocular and multi-view depth, image
> L5: You load a model by its id and get the original network's output, faster.
> L12: - **portable**: the original network in plain PyTorch, checked against the authors' code. Validated on CPU, NVIDIA

## 星数曲线

```mermaid
xychart-beta
    title "kleinicke/fastforks 星数(近 6 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 65 --> 71
    line [66, 67, 68, 69, 70, 70]
```

2026-12-16 66 → 2026-12-22 70（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `25cdc2a384ad` · [字段定义](../../DATASET.md)*
