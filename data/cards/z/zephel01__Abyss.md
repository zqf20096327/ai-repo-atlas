# zephel01/Abyss

⭐ 88 · Cuda · MIT · 推送 2026-12-19 · [GitHub](https://github.com/zephel01/Abyss) · [官网](https://huggingface.co/zephel01) · 个人维护

**在单张消费级 GPU 上运行超大 MoE 模型的本地推理引擎**

面向个人 PC 的 MoE 大模型推理引擎：把高频专家保留在显存、次级放入锁页内存、其余放在 NVMe SSD 并按需搬运，使超出显存容量的模型可用速度运行。提供浏览器聊天界面和 OpenAI/Anthropic 兼容 API，支持思考与工具调用。自带 setup 脚本按 GPU/RAM 容量自动选量化文件、下载校验并编译；无编译器时可下载预编译引擎。支持 CUDA、ROCm/HIP 与 DGX Spark。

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

- 专家分层驻留 VRAM/RAM/NVMe，单卡运行 50-280 GB MoE 模型
- 提供浏览器聊天与 OpenAI/Anthropic 兼容 API，含思考与工具调用
- setup 脚本检测硬件、按 VRAM+RAM 推荐 PC 规格量化文件并校验 SHA-256
- 支持 CUDA、AMD ROCm/HIP（实验性）与 DGX Spark

## 适用场景

- 在 12-32 GB 显存的游戏 PC 上本地跑 DeepSeek/GLM/Qwen 大模型
- 本地起 OpenAI 兼容 API 给其他应用调用
- 在 DGX Spark 或 AMD 显卡上部署 MoE 推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L23: Abyss is an inference engine for large mixture-of-experts (MoE) models on one PC. It keeps the most-used experts in
> L26: thinking and tool calls, all on your own machine.
> L125: 3. compiles the engine for your GPU (`120a` on RTX 50)

## 星数曲线

```mermaid
xychart-beta
    title "zephel01/Abyss 星数(近 21 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 37 --> 92
    line [41, 42, 43, 44, 47, 50, 54, 55, 56, 57, 58, 60, 61, 66, 72, 76, 79, 81, 82, 85, 88]
```

2026-11-20 41 → 2026-12-19 88（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `133ab29a65ae` · [字段定义](../../DATASET.md)*
