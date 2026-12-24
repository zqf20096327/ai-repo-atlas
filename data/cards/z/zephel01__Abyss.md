# zephel01/Abyss

⭐ 90 · Cuda · MIT · 推送 2026-12-23 · [GitHub](https://github.com/zephel01/Abyss) · [官网](https://huggingface.co/zephel01) · 个人维护

**在单张消费级 GPU 上运行超大 MoE 模型的本地推理引擎**

面向单机场景的 MoE 大模型推理引擎：将专家权重分层存放于 VRAM、锁定内存页与 NVMe SSD，按对话需要调度，使 50-280 GB 的模型在一张消费级显卡上以可用速度运行。提供浏览器聊天界面及 OpenAI/Anthropic 兼容 API，支持思维链与工具调用。自带 setup 脚本一键下载 Hugging Face GGUF 量化模型并按 PC 规格（GPU/RAM）选尺寸；可在 RTX 5090 上与 llama.cpp 对比测速，支持 DGX Spark 与 AMD HIP，无编译器时可下载预编译引擎。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 专家权重在 VRAM/RAM/NVMe SSD 间自动分载与调度
- OpenAI/Anthropic 兼容 API + 浏览器聊天，含 thinking 与 tool calls
- setup 脚本按 GPU/RAM 规格自动匹配 GGUF 量化文件并校验 SHA-256
- 支持 CUDA/ROCm/DGX Spark，无编译器可用预编译引擎

## 适用场景

- 在 16-32 GB 显存的消费级显卡上本地运行 DeepSeek/GLM/Qwen 大模型
- 本地起一个 OpenAI 兼容 API 给自己的应用调用
- 没有大显存时用 NVMe SSD 换取超大 MoE 模型的可用推理速度

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L23: Abyss is an inference engine for large mixture-of-experts (MoE) models on one PC. It keeps the most-used experts in
> L25: model larger than your GPU runs at usable speed. You get a browser chat and OpenAI- / Anthropic-compatible APIs, wi
> L59: RTX 5090 capped at 8 / 12 / 16 GB, 4K prompt + 512 tokens: decode 156 / 209 / 262 tok/s against llama.cpp's 106 / 1

## 星数曲线

```mermaid
xychart-beta
    title "zephel01/Abyss 星数(近 22 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 40 --> 94
    line [44, 47, 50, 54, 55, 56, 57, 58, 60, 61, 66, 72, 76, 79, 81, 82, 85, 88, 87, 88, 89, 90]
```

2026-11-25 44 → 2026-12-24 90（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `841dc8d5e9ad` · [字段定义](../../DATASET.md)*
