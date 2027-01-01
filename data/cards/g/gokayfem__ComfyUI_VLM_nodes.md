# gokayfem/ComfyUI_VLM_nodes

⭐ 600 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/gokayfem/ComfyUI_VLM_nodes) · [官网](https://gokayfem.github.io/ComfyUI_VLM_nodes/) · 个人维护

**面向 ComfyUI 用户的视觉语言模型节点包**

为 ComfyUI 提供视觉语言、结构化提示、音频与工具类节点的扩展包。Modern VLM 节点提供 12 项精选模型选择器（Qwen3-VL、SmolVLM2、InternVL、Gemma 3 等），另设 Legacy 兼容节点容纳旧型号与超大模型；包含 Florence-2 字幕/OCR/检测、SAM2/SAM3 掩膜处理、开放词汇检测、基于自适应帧采样的视频时序推理，以及 llama.cpp/GGUF 本地加载与托管 LLM/VLM API 调用。输出采用带版本号的 VLM_DETECTIONS 等类型化 socket，支持 token 流式输出；适配 ComfyUI 现有的 CUDA/ROCm/Metal/XPU/CPU 设备，不替换其 PyTorch 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Modern VLM 统一接口覆盖 12 个精选生产模型，旧工作流保持向后兼容
- 类型化检测/跟踪/事件 socket（VLM_DETECTIONS 等，带 JSON schema 与版本号）
- 自适应帧采样与像素预算节点降低视频分析输入量（示例中 60 帧选 10 帧，11.38× 输入缩减）
- 支持 llama.cpp/GGUF 本地运行及 OpenAI 兼容的托管 API

## 适用场景

- 在 ComfyUI 工作流中用 VLM 做图像描述、VQA 与 OCR
- 对视频做自适应采样的时序推理与事件提取
- 从检测/分割结果生成掩膜、抠图与实例图
- 通过托管 API 在无本地 GPU 的流程中调用 VLM

## 场景标签

`多模态` `目标检测` `OCR` · 领域:感知与多模态

## 证据(README 行号)

> L5: Production-oriented vision-language, structured prompting, audio, and utility
> L14: The **Modern VLM** node provides one stable interface with a deliberately
> L104: - **Florence-2**: captioning, OCR, detection, region captioning, and referring

## 星数曲线

```mermaid
xychart-beta
    title "gokayfem/ComfyUI_VLM_nodes 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-10", "2026-12-21", "2026-12-28", "2027-01-01"]
    y-axis "stars" 594 --> 601
    line [595, 596, 597, 599, 600, 600]
```

2026-12-03 595 → 2027-01-01 600（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `9a00310f2c62` · [字段定义](../../DATASET.md)*
