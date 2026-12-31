# nnstreamer/nnstreamer

⭐ 800 · C++ · LGPL-2.1 · 推送 2026-12-28 · [GitHub](https://github.com/nnstreamer/nnstreamer) · [官网](https://nnstreamer.ai) · 组织维护

**GStreamer 插件集：让开发者用流管线运行神经网络模型**

NNStreamer 是一组 GStreamer 插件，让 GStreamer 开发者把神经网络模型作为普通媒体过滤器/转换节点接入流管线，让神经网络开发者方便地管理媒体流管线与过滤器；支持单管线中的多模型组合与多源多路径流。官方为 Tizen/Ubuntu/Android/Yocto/macOS 提供发布包与 CI 构建，提供 C/C#（官方）与 Java（Android）API，并通过多种子插件接入硬件加速。README 注明部分组件仍在设计阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | LGPL-2.1 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 将神经网络模型作为 GStreamer 媒体过滤器使用，支持多模型组合与多模态管线
- Tizen/Ubuntu/Android/Yocto/macOS 多平台官方发布包与 CI 构建
- 硬件加速子插件：TensorRT/Edge-TPU/OpenVINO/SNPE/QNN/ARMNN/Hailo 等
- 提供 C/C#（官方）与 Java（Android）API，Android 交付 nnstreamer.aar

## 适用场景

- 在 GStreamer 多媒体流管线中嵌入神经网络推理节点
- 在 Tizen、嵌入式与 IoT 设备上部署流式 AI 应用
- 以摄像头等多源流为输入构建姿态估计、图像分类、目标检测等示例应用

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L14: NNStreamer is a set of Gstreamer plugins that allow
> L48: - Provide neural network framework connectivities (e.g., tensorflow, caffe) for gstreamer streams.
> L127: Although a framework may accelerate transparently as Tensorflow-GPU does, nnstreamer provides various hardware acc

## 星数曲线

```mermaid
xychart-beta
    title "nnstreamer/nnstreamer 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-16", "2026-12-30", "2026-12-31"]
    y-axis "stars" 798 --> 801
    line [799, 800, 799, 800, 800]
```

2026-12-02 799 → 2026-12-31 800（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `bbd21eff0566` · [字段定义](../../DATASET.md)*
