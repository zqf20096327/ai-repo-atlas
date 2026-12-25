# vlang-science/llama.v

⭐ 24 · V · MIT · 推送 2026-12-23 · [GitHub](https://github.com/vlang-science/llama.v) · [官网](https://vlang-science.github.io/llama.v/) · 组织维护

**V 语言编写的 GGUF 本地推理工具：文本/图像/音频/嵌入**

用 V 语言实现的命令行工具，读取小型 GGUF 模型生成文本，支持 Llama、Qwen、Gemma、GPT-2、LFM2 等模型家族，后端覆盖 CPU、Vulkan、CUDA、Metal、OpenCL。功能包含 GBNF/JSON Schema 语法约束采样、多种投机解码策略、LoRA 适配器与控制向量加载、图像提示、音频转写、嵌入输出，以及 CPU/GPU 层级切分放置。通过 `v install --locked` 安装依赖并从源码编译，仓库附带 1.2 MB 示例模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 CPU/Vulkan/CUDA/Metal/OpenCL 多后端推理
- GBNF 与 JSON Schema 约束生成，含触发词延迟约束
- 多种 ngram 投机解码模式，兼容 llama.cpp lookup 缓存格式
- 图像提示、WAV/FLAC/MP3 音频转写与文本/多模态嵌入

## 适用场景

- 在本地命令行用小型 GGUF 模型生成文本
- 在无 GPU 机器上运行量化小模型推理
- 用语法约束让模型输出符合 JSON 结构
- 为文本、图像、音频生成嵌入向量

## 场景标签

`推理引擎` `语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L26: llama.v is a command-line tool written in V that generates text with small GGUF models, including Llama, Qwen, Gemm

## 星数曲线

```mermaid
xychart-beta
    title "vlang-science/llama.v 星数(近 5 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-25"]
    y-axis "stars" 20 --> 25
    line [21, 22, 23, 24, 24]
```

2026-12-13 21 → 2026-12-25 24（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `7d227c670a1e` · [字段定义](../../DATASET.md)*
