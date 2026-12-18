# zephel01/Abyss

⭐ 85 · Cuda · MIT · 推送 2026-12-17 · [GitHub](https://github.com/zephel01/Abyss) · [官网](https://huggingface.co/zephel01) · 个人维护

**在单张消费级 GPU 上运行 50-280 GB MoE 大模型的推理引擎**

面向单机本地部署的 MoE 模型推理引擎（llama.cpp 派生），按使用频率把专家权重分层放置于 VRAM、锁页内存与 NVMe SSD 并随对话动态搬运，使超出显存的模型可运行。提供浏览器聊天界面与 OpenAI/Anthropic 兼容 API，支持思考链与工具调用。setup 脚本检查硬件、编译引擎（无编译器时下载预编译版）、下载并校验模型，按 GPU+RAM 尺寸自动选择量化文件；支持 NVIDIA/AMD（HIP/DGX Spark），带 CPU lane 校准与基准测试工具。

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

- 专家权重分层放置于 VRAM/RAM/NVMe 并动态换入换出
- 浏览器聊天 + OpenAI/Anthropic 兼容 API，支持工具调用
- setup 按 GPU+RAM 自动匹配量化文件并校验 SHA-256
- 支持 CUDA、ROCm/HIP 与 DGX Spark；无编译器可用预编译引擎

## 适用场景

- 单张消费级 GPU 的 PC 上本地运行超大 MoE 模型
- 本地起 OpenAI 兼容 API 供其他应用接入
- 按自家硬件（显存/内存/SSD）选择合适的 GGUF 量化档位

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L23: Abyss is an inference engine for large mixture-of-experts (MoE) models on one PC. It keeps the most-used experts in
> L25: model larger than your GPU runs at usable speed. You get a browser chat and OpenAI- / Anthropic-compatible APIs, wi
> L124: 3. compiles the engine for your GPU (`120a` on RTX 50)

## 星数曲线

```mermaid
xychart-beta
    title "zephel01/Abyss 星数(近 21 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 36 --> 89
    line [40, 41, 42, 43, 44, 47, 50, 54, 55, 56, 57, 58, 60, 61, 66, 72, 76, 79, 81, 82, 85]
```

2026-11-19 40 → 2026-12-18 85（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `f300f84c9e80` · [字段定义](../../DATASET.md)*
