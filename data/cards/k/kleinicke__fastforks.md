# kleinicke/fastforks

⭐ 68 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/kleinicke/fastforks) · [官网](https://fastforks.dev) · 个人维护

**面向 CV 开发者的统一 API 快速视觉模型推理库**

为已发表的视觉模型（立体匹配、深度估计、SAM 分割、检测、OCR、姿态、抠图、超分、插值等 22 类任务）提供统一加载接口：按 id 加载模型，输出与原网络一致，速度更快。每类任务提供 portable（纯 PyTorch，经作者代码校验，支持 CPU/CUDA/MPS）与 kernels（自研 CUDA/Metal 内核）双后端，auto 模式自动选择；支持 pip 安装、权重 SHA-256 校验缓存、TensorRT/ONNX 导出、命令行列举与基准测试，并可作为 ComfyUI 节点包使用。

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

- 22 类视觉任务统一 API，按 id 加载即得原网络输出
- portable 与 CUDA/Metal kernels 双后端，auto 自动回退
- 权重首次使用时下载并校验 SHA-256，支持本地权重路径
- ComfyUI 节点包，Windows/Linux/macOS 可用

## 适用场景

- 在 ComfyUI 中做深度估计与抠图预处理
- 批量推理立体匹配/光流/多视图深度任务
- 部署时按商业许可标志筛选可用模型
- 导出 ONNX/TensorRT 用于生产部署

## 场景标签

`图像视频处理` `目标检测` `OCR` · 领域:感知与多模态

## 证据(README 行号)

> L5: You load a model by its id and get the original network's output, faster.
> L12: - **portable**: the original network in plain PyTorch, checked against the authors' code. Validated on CPU, NVIDIA
> L119: Requirements: Python >= 3.11 and PyTorch >= 2.8. Metal kernels run on Apple silicon (see the usage guide). The CUD

## 星数曲线

```mermaid
xychart-beta
    title "kleinicke/fastforks 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 65 --> 69
    line [66, 67, 68]
```

2026-12-16 66 → 2026-12-18 68（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `d6a47d5da41e` · [字段定义](../../DATASET.md)*
