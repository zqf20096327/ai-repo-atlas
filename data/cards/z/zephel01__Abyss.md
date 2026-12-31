# zephel01/Abyss

⭐ 104 · Cuda · MIT · 推送 2026-12-30 · [GitHub](https://github.com/zephel01/Abyss) · [官网](https://huggingface.co/zephel01) · 个人维护

**单张消费级 GPU 上分层加载运行超大 MoE 模型的本地推理引擎**

面向单机场景的 MoE 模型推理引擎：将常用专家置于 VRAM、次级专家置于锁页内存、其余放在 NVMe SSD，随对话按需搬运，使超出显存容量的模型可运行。提供浏览器聊天界面与 OpenAI/Anthropic 兼容 API，支持 thinking 与工具调用。配套 setup 脚本按 GPU/RAM 组合自动选量化档位、下载 GGUF 并校验 SHA-256、编译引擎，另有校准与基准测试工具。要求 Linux（Ubuntu 测试）或 Windows 11，从源码编译 llama.cpp 引擎，支持 CUDA 与 ROCm（HIP）后端及 DGX Spark。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 专家分层存储于 VRAM/RAM/SSD 并按需搬运
- 浏览器聊天 + OpenAI/Anthropic 兼容 API，支持 thinking 与工具调用
- setup 脚本按机器配置选档、下载校验、编译引擎
- 支持 CUDA、ROCm（--backend hip）与 DGX Spark (ARM64)

## 适用场景

- 在 12-32 GB 显存的单机上运行 50-280 GB 的 MoE 大模型
- 本地提供 OpenAI/Anthropic 兼容接口给其他应用调用
- 按显存与内存组合选择合适的 GGUF 量化档位

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L23: Abyss is an inference engine for large mixture-of-experts (MoE) models on one PC. It keeps the most-used experts in
> L25: model larger than your GPU runs at usable speed. You get a browser chat and OpenAI- / Anthropic-compatible APIs, wi
> L133: 3. compiles the engine for your GPU (`120a` on RTX 50)

## 星数曲线

```mermaid
xychart-beta
    title "zephel01/Abyss 星数(近 22 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 52 --> 108
    line [56, 57, 58, 60, 61, 66, 72, 76, 79, 81, 82, 85, 88, 87, 88, 89, 90, 97, 100, 101, 104, 104]
```

2026-12-02 56 → 2026-12-31 104（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `5ffd711e47d3` · [字段定义](../../DATASET.md)*
