# zephel01/Abyss

⭐ 100 · Cuda · MIT · 推送 2026-12-26 · [GitHub](https://github.com/zephel01/Abyss) · [官网](https://huggingface.co/zephel01) · 个人维护

**单张消费级 GPU 上运行 50-280GB MoE 大模型的本地推理引擎**

面向单 PC 的 MoE 模型推理引擎，将高频专家置于 VRAM、次级专家置于锁定 RAM、其余放在 NVMe SSD，按对话需要搬移，使超过显存容量的模型以可用速度运行。提供浏览器聊天界面及 OpenAI/Anthropic 兼容 API，支持思考与工具调用，全部在本机运行。提供按 GPU/RAM 组合划分的预量化 GGUF 模型表与一键 setup 脚本，Windows 提供批处理入口与预编译引擎回退。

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

- 专家分层放置于 VRAM/RAM/NVMe SSD 并按需搬移
- OpenAI 与 Anthropic 兼容 API，支持 thinking 与 tool calls
- 按 GPU+RAM 组合命名的官方 GGUF 量化文件，一条命令完成 setup
- 支持 CUDA、ROCm/HIP 与 DGX Spark，无编译器时可下载预编译引擎

## 适用场景

- 在 12-32GB 显存的消费级显卡上本地运行 DeepSeek/GLM/Qwen 等 MoE 模型
- 本地起 OpenAI 兼容 API 供其他应用调用
- 在 DGX Spark 上运行量化大模型

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L23: Abyss is an inference engine for large mixture-of-experts (MoE) models on one PC. It keeps the most-used experts in
> L25: model larger than your GPU runs at usable speed. You get a browser chat and OpenAI- / Anthropic-compatible APIs, wi
> L125: 3. compiles the engine for your GPU (`120a` on RTX 50)

## 星数曲线

```mermaid
xychart-beta
    title "zephel01/Abyss 星数(近 21 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27"]
    y-axis "stars" 50 --> 104
    line [54, 55, 56, 57, 58, 60, 61, 66, 72, 76, 79, 81, 82, 85, 88, 87, 88, 89, 90, 97, 100]
```

2026-11-28 54 → 2026-12-27 100（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `22b6d2f65ada` · [字段定义](../../DATASET.md)*
