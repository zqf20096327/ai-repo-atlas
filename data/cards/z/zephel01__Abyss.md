# zephel01/Abyss

⭐ 89 · Cuda · MIT · 推送 2026-12-22 · [GitHub](https://github.com/zephel01/Abyss) · [官网](https://huggingface.co/zephel01) · 个人维护

**在单张消费级 GPU 上分层卸载运行超大 MoE 模型的推理引擎**

面向单 PC 的 MoE 大模型推理引擎：将高频专家驻留显存、次高频存于锁定内存、其余置于 NVMe SSD，按对话需要迁移，使超出显存容量的模型可用速度运行。提供浏览器聊天界面与 OpenAI/Anthropic 兼容 API，支持思考与工具调用。通过 git clone + 脚本安装，脚本检查硬件、装 Python 依赖、拉取 llama.cpp 源码编译并下载 GGUF 模型；无编译器时可下载预编译引擎。支持 Linux 与 Windows 11，CUDA 与 ROCm 后端。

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

- 专家分层卸载：VRAM + 锁定内存 + NVMe SSD
- 浏览器聊天与 OpenAI/Anthropic 兼容 API，含思考与工具调用
- 提供按 GPU/内存规格命名的自有 GGUF 与一键 setup 脚本
- 支持 CUDA、ROCm/HIP 后端及 DGX Spark

## 适用场景

- 在 12-32 GB 显存的消费级显卡上本地运行 50-280 GB 的 MoE 模型
- 本地起一个 OpenAI 兼容 API 给自己的应用调用
- 在 DGX Spark 上部署 Qwen3.8 / GLM-5.3-Flash 等模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L23: Abyss is an inference engine for large mixture-of-experts (MoE) models on one PC. It keeps the most-used experts in
> L25: model larger than your GPU runs at usable speed. You get a browser chat and OpenAI- / Anthropic-compatible APIs, wi
> L125: 3. compiles the engine for your GPU (`120a` on RTX 50)

## 星数曲线

```mermaid
xychart-beta
    title "zephel01/Abyss 星数(近 22 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 39 --> 93
    line [43, 44, 47, 50, 54, 55, 56, 57, 58, 60, 61, 66, 72, 76, 79, 81, 82, 85, 88, 87, 88, 89]
```

2026-11-24 43 → 2026-12-23 89（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `b0d9b1a1bb43` · [字段定义](../../DATASET.md)*
