# zephel01/Abyss

⭐ 104 · Cuda · MIT · 推送 2026-12-30 · [GitHub](https://github.com/zephel01/Abyss) · [官网](https://huggingface.co/zephel01) · 个人维护

**在单张消费级 GPU 上运行 50-280 GB MoE 大模型的本地推理引擎**

面向单 PC 的 MoE 推理引擎：将高频 expert 常驻 VRAM、次级放入 pinned RAM、其余放在 NVMe SSD，按对话需要换入换出，使超过显存容量的模型可用速度运行。提供浏览器聊天界面与 OpenAI/Anthropic 兼容 API，支持 thinking 与 tool calls。通过 setup 脚本按 GPU/RAM 规格自动选择并下载 GGUF 量化文件，编译适配 GPU 的引擎，附带校准、自检与基准工具；无编译器时可下载预编译引擎。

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

- expert 分层放置于 VRAM/RAM/NVMe SSD 的推理引擎
- 浏览器聊天 + OpenAI/Anthropic 兼容 API，支持 thinking 与 tool calls
- 按 GPU VRAM 与 RAM 规格命名的自建 GGUF 仓库，一条命令完成部署
- 支持 NVIDIA CUDA、AMD ROCm/HIP 与 DGX Spark

## 适用场景

- 在 12-32 GB 显存的消费级 GPU 上本地运行超显存容量的 MoE 模型
- 本地起 OpenAI 兼容 API 供其他应用调用
- 在 DGX Spark 等统一内存设备上部署大模型

## 场景标签

`推理引擎` `模型量化` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L23: Abyss is an inference engine for large mixture-of-experts (MoE) models on one PC. It keeps the most-used experts in
> L25: model larger than your GPU runs at usable speed. You get a browser chat and OpenAI- / Anthropic-compatible APIs, wi
> L124: 2. installs the Python packages into `.venv` and fetches llama.cpp's source at the pinned commit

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `9fe58c1ef6f0` · [字段定义](../../DATASET.md)*
