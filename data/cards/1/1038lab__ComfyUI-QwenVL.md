# 1038lab/ComfyUI-QwenVL

⭐ 950 · Python · GPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/1038lab/ComfyUI-QwenVL) · 组织维护 · 中文 README

**ComfyUI 节点：接入 Qwen-VL 系列做多模态生成与分析**

为 ComfyUI 提供的 custom node 套件，将阿里云 Qwen-VL 系列（Qwen2.5-VL、Qwen3-VL 2B–32B、Qwen3.5-VL、Qwen3.6-VL MoE、Qwen3.8-VL）及 Qwen3 文本模型接入 ComfyUI 工作流。采用双引擎架构：GGUF 经 llama-cpp-python，HF 模型经 Transformers，可选 SageAttention。功能涵盖图像理解、视频帧序列分析（含 token 预算自动缩放）、提示词增强、自动模型下载与量化选择（4-bit/8-bit/FP16）。安装需先克隆到 ComfyUI/custom_nodes 并安装依赖，GGUF 节点需另装支持视觉的 llama-cpp-python wheel。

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

- 双引擎后端：GGUF（llama.cpp）与 PyTorch（Transformers + SageAttention）
- 图像与视频帧序列输入，视频按 token 预算自动缩放防止 OOM
- 首次使用自动从 Hugging Face 下载模型，支持 FP8/8-bit/4-bit 量化
- 内置提示词增强节点与 HuggingFace 模型下载器工具节点

## 适用场景

- 在 ComfyUI 工作流中对图像进行理解与描述生成
- 分析视频帧序列内容
- 为图像生成工作流增强文本提示词
- 在显存受限时用 GGUF 量化模型运行多模态推理

## 场景标签

`多模态` `推理引擎` · 领域:感知与多模态

## 证据(README 行号)

> L14: The ComfyUI-QwenVL suite brings Alibaba Cloud’s next-generation vision-language and reasoning models into ComfyUI. 
> L76: * **Standard & Advanced Nodes**: Includes a simple QwenVL node for quick use and a QwenVL (Advanced) node with fine
> L93: ## **🚀 Installation**

## 星数曲线

```mermaid
xychart-beta
    title "1038lab/ComfyUI-QwenVL 星数(近 18 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28"]
    y-axis "stars" 932 --> 951
    line [933, 935, 936, 937, 938, 937, 936, 937, 938, 939, 940, 942, 943, 944, 945, 946, 948, 950]
```

2026-11-29 933 → 2026-12-28 950（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `8c6dc7eda372` · [字段定义](../../DATASET.md)*
