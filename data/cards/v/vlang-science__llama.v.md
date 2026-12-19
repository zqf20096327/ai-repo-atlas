# vlang-science/llama.v

⭐ 24 · V · MIT · 推送 2026-12-14 · [GitHub](https://github.com/vlang-science/llama.v) · [官网](https://vlang-science.github.io/llama.v/) · 个人维护

**用 V 语言编写的 GGUF 本地文本/多模态推理命令行工具**

llama.v 是以 V 语言实现的命令行推理工具，读取小型 GGUF 模型生成文本，支持 Llama、Qwen、Gemma、GPT-2、LFM2 等模型。关键机制包括：采样器管线（top-k/top-p/min-p/mirostat/DRY 重复惩罚）、GBNF 与 JSON Schema 约束生成、投机解码（draft 模型与多种 ngram 模式）、LoRA 适配器与控制向量加载、图像提示与音频转录（Qwen3-ASR）、文本/图像/音频嵌入。推理后端覆盖 CPU 及 Vulkan/CUDA/Metal/OpenCL，从源码用 V 编译构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 GGUF 模型的文本生成、图像提示与 WAV/FLAC/MP3 音频转录
- 提供 GBNF 语法与 JSON Schema 约束输出、FIM 补全与 Qwen3 思考模式
- 投机解码支持 draft 模型与 5 种 ngram 投机类型（含 llama.cpp lookup 缓存格式）
- CPU 与 Vulkan/CUDA/Metal/OpenCL 后端可选，支持 LoRA 与控制向量加载

## 适用场景

- 在本地 CPU 或 GPU 上用小模型生成文本
- 约束模型输出符合指定 JSON Schema 或语法
- 对音频文件做本地语音转录并生成嵌入向量

## 场景标签

`推理引擎` `语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L26: llama.v is a command-line tool written in V that generates text with small GGUF models, including Llama, Qwen, Gemm
> L28: ## Run on CPU
> L155: Select a backend with `--backend vulkan`, `--backend cuda`, `--backend metal`, or `--backend opencl`. The `--gpu` 

## 星数曲线

```mermaid
xychart-beta
    title "vlang-science/llama.v 星数(近 5 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-19"]
    y-axis "stars" 20 --> 25
    line [21, 22, 23, 24, 24]
```

2026-12-13 21 → 2026-12-19 24（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `6d5fb2f19ec2` · [字段定义](../../DATASET.md)*
