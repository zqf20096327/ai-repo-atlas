# Kim2091/vapourkit

⭐ 109 · TypeScript · GPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/Kim2091/vapourkit) · [官网](https://www.vapourkit.app/) · 个人维护

**面向视频超分需求的 VapourSynth 图形前端**

Windows 与 Linux 桌面应用，通过 VapourSynth 与 AI 模型对视频进行放大与修复。用户选择视频、选择放大模型、配置输出后一键处理，支持实时预览、内置对比查看器、批量队列与自定义 VapourSynth 滤镜链，可导入 ONNX 模型并分享 .vkfilter/.vkworkflow 模板。推理后端按平台提供 TensorRT、DirectML、NCNN Vulkan、MIGraphX。安装为压缩包/安装器或 AppImage，首次启动向导在私有虚拟环境中安装 VapourSynth、插件与模型，不写入全局 Python。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四种推理后端按操作系统与 GPU 自动可用：TensorRT/DirectML/NCNN Vulkan/MIGraphX
- 拖放视频、选模型、一键超分的图形化流程，含实时预览与对比查看器
- 可导入自定义 ONNX 模型，保存并分享滤镜与工作流模板
- 首启向导在私有 venv 安装依赖，不污染全局 Python、无需 sudo

## 适用场景

- 把低分辨率老视频批量放大到高分辨率
- 用图形界面组合 VapourSynth 滤镜做视频修复
- 在 AMD/Intel/NVIDIA 不同 GPU 上选择可用的推理后端跑超分

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L8: **Vapourkit** is a free, open-source application for upscaling and enhancing videos with VapourSynth and AI models. 
> L60: - **AI Video Upscaling**: Upscale videos with high-quality AI models

## 星数曲线

```mermaid
xychart-beta
    title "Kim2091/vapourkit 星数(近 10 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-22", "2026-12-25"]
    y-axis "stars" 100 --> 110
    line [101, 102, 103, 104, 105, 106, 107, 108, 109, 109]
```

2026-11-26 101 → 2026-12-25 109（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `2a30e5c3849a` · [字段定义](../../DATASET.md)*
