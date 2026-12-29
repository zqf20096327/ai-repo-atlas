# kleinicke/fastforks

⭐ 93 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/kleinicke/fastforks) · [官网](https://fastforks.dev) · 个人维护

**为开发者提供统一 API 加速运行的视觉模型推理库**

以统一 load(id) 接口运行已发布的视觉模型，覆盖立体匹配、单目/多视角深度、分类、分割（含 SAM）、目标检测、OCR、姿态估计、抠图、插帧、3D 医疗分割等约 20 类任务，输出与原网络一致的结果。每个模型提供 portable（纯 PyTorch）与 kernels（CUDA/Metal 自研内核）双后端，按 GPU 与驱动自动选择；权重首次使用时下载并做 SHA-256 校验。要求 Python ≥3.10、PyTorch ≥2.8；kernels 仅在 NVIDIA sm_80+ 或 Apple silicon 上运行。另以 ComfyUI 节点包形式提供。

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

- 统一 API 加载约 20 类视觉任务的模型并返回原始输出
- portable/kernels 双后端，按设备自动选择（CUDA sm_80+/Metal）
- 模型权重首次使用时下载并校验 SHA-256，可离线预下载
- 提供 ComfyUI 节点包，每任务一个节点

## 适用场景

- 在同一套代码里切换不同视觉模型做深度估计或分割
- 在支持的 NVIDIA GPU 或 Apple silicon 上加速现有视觉模型推理
- 通过 ComfyUI 节点在图像工作流中调用这些模型

## 场景标签

`推理引擎` `目标检测` `OCR` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: Faster versions of published vision models behind one API: stereo matching, monocular and multi-view depth, image
> L5: You load a model by its id and get the original network's output, faster.
> L10: Every model has two backends; kernels run only where the GPU and driver fit (otherwise `auto` uses portable):

## 星数曲线

```mermaid
xychart-beta
    title "kleinicke/fastforks 星数(近 12 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 64 --> 95
    line [66, 67, 68, 69, 70, 80, 83, 85, 88, 91, 93, 93]
```

2026-12-16 66 → 2026-12-29 93（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `617d390240d2` · [字段定义](../../DATASET.md)*
