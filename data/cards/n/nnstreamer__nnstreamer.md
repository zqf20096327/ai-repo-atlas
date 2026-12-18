# nnstreamer/nnstreamer

⭐ 799 · C++ · LGPL-2.1 · 推送 2026-12-13 · [GitHub](https://github.com/nnstreamer/nnstreamer) · [官网](https://nnstreamer.ai) · 组织维护

**为 GStreamer 开发者与神经网络开发者提供的神经网络流处理插件集**

NNStreamer 是一组 GStreamer 插件，使 GStreamer 开发者可在流管道中接入神经网络模型，神经网络开发者可用流管道方式管理模型与过滤器。机制上把神经网络模型作为媒体过滤器/转换器，支持单管道多模型组合、多源多路径多模态流。官方发布覆盖 Tizen、Ubuntu、Android、Yocto、macOS，提供 C/C# API，并通过子插件接入多种硬件加速与推理运行时。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | LGPL-2.1 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 神经网络模型可作为 GStreamer 媒体过滤器使用
- 单管道组合多个模型，多源多路径多模态流
- 提供 TensorRT/Edge-TPU/SNPE/QNN/ARMNN 等加速子插件
- 覆盖 Tizen/Ubuntu/Android/Yocto/macOS 多平台发布

## 适用场景

- 在媒体流管道中嵌入图像分类/姿态估计/目标检测模型
- 构建设备端多模型组合的智能媒体处理管道
- 在 Movidius/Edge-TPU/TensorRT 等硬件上运行神经网络流管道

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L14: NNStreamer is a set of Gstreamer plugins that allow
> L15: Gstreamer developers to adopt neural network models easily and efficiently and
> L47: - Provide neural network framework connectivities (e.g., tensorflow, caffe) for gstreamer streams.

## 星数曲线

```mermaid
xychart-beta
    title "nnstreamer/nnstreamer 星数(近 5 点)"
    x-axis ["2026-11-19", "2026-11-22", "2026-12-04", "2026-12-16", "2026-12-18"]
    y-axis "stars" 798 --> 801
    line [800, 799, 800, 799, 799]
```

2026-11-19 800 → 2026-12-18 799（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `ab62d0a06a2a` · [字段定义](../../DATASET.md)*
