# 1038lab/ComfyUI-QwenVL

⭐ 944 · Python · GPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/1038lab/ComfyUI-QwenVL) · 个人维护 · 中文 README

**ComfyUI 节点：接入 Qwen-VL 系列做多模态图像视频理解**

为 ComfyUI 提供 Qwen-VL 系列视觉语言模型的自定义节点集，覆盖 Qwen2.5-VL、Qwen3-VL（2B–32B，Instruct/Thinking）、Qwen3.5/3.6(MoE)/3.8-VL 及文本-only 的 Qwen3 prompt 增强节点。采用双推理引擎：GGUF 走 llama.cpp（llama-cpp-python），HF 模型走 Transformers，并支持 SageAttention/Flash Attention/FP8 与 4/8-bit 量化。节点接收图像或视频帧序列输入，用户经 preset/custom prompt 获得文本输出；模型首次使用时自动从 Hugging Face 下载，也提供手动下载节点与 CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双引擎架构：GGUF（llama.cpp）与 PyTorch（Transformers+SageAttention）
- 支持 4-bit/8-bit/FP16 量化与 FP8 模型的硬件感知回退
- 视频输入自动缩放与 token 预算估算，防上下文溢出与 OOM
- HuggingFace 模型自动下载及 hf-mirror.com 国内加速选项

## 适用场景

- 在 ComfyUI 工作流里用 Qwen-VL 做图像理解与描述生成
- 用 GGUF 量化模型在显存受限时运行视觉语言推理
- 对视频帧序列做长序列分析
- 用文本模型节点增强图像生成 prompt

## 场景标签

`多模态` · 领域:感知与多模态

## 证据(README 行号)

> L3: The ComfyUI-QwenVL suite brings Alibaba Cloud’s next-generation vision-language and reasoning models into ComfyUI. F
> L64: * **Image & Video Support**: Accepts both single images and video frame sequences as input.
> L96: - **QwenVL**: Quick vision-language inference (image/video + preset/custom prompts).

## 星数曲线

```mermaid
xychart-beta
    title "1038lab/ComfyUI-QwenVL 星数(近 16 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-19", "2026-12-20", "2026-12-23"]
    y-axis "stars" 929 --> 945
    line [930, 932, 933, 935, 936, 937, 938, 937, 936, 937, 938, 939, 940, 942, 943, 944]
```

2026-11-24 930 → 2026-12-23 944（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `d691e7b7ac89` · [字段定义](../../DATASET.md)*
