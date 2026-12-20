# vlang-science/llama.v

⭐ 24 · V · MIT · 推送 2026-12-18 · [GitHub](https://github.com/vlang-science/llama.v) · [官网](https://vlang-science.github.io/llama.v/) · 组织维护

**V 语言编写的 GGUF 模型命令行推理工具**

llama.v 是用 V 编写的命令行工具，生成小体积 GGUF 模型的文本，支持 Llama、Qwen、Gemma、GPT-2、LFM2 等模型，后端覆盖 CPU、Vulkan、CUDA、Metal、OpenCL。功能包括采样器与 mirostat/DRY 采样控制、GBNF/JSON Schema 语法约束生成、图像与音频多模态输入、文本/图像/音频嵌入、推测解码（草稿模型与多种 n-gram 模式）、LoRA 适配器与控制向量加载、CPU-GPU 分层卸载。需 V 0.5.3+，通过 `v install --locked` 安装依赖并编译。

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

- 文本生成、图像提示、音频转录与多模态嵌入（文本/图像/音频）
- GBNF 与 JSON Schema 约束生成，含触发词延迟约束
- 推测解码支持草稿模型与多种 n-gram 草稿模式
- CPU-GPU 分层卸载，`--n-gpu-layers auto` 自动规划

## 适用场景

- 在 CPU 或 GPU 上本地运行 GGUF 小模型的文本生成
- 用 JSON Schema/语法约束让模型输出结构化内容
- 对文本、图像、音频批量生成嵌入向量
- 加载 LoRA 适配器或控制向量调整模型行为

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L26: llama.v is a command-line tool written in V that generates text with small GGUF models, including Llama, Qwen, Gemm
> L35: ./llama-v -m models/stories260K.gguf -p 'Once upon a time' -n 32

## 星数曲线

```mermaid
xychart-beta
    title "vlang-science/llama.v 星数(近 5 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-20"]
    y-axis "stars" 20 --> 25
    line [21, 22, 23, 24, 24]
```

2026-12-13 21 → 2026-12-20 24（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `e44d1e26f391` · [字段定义](../../DATASET.md)*
