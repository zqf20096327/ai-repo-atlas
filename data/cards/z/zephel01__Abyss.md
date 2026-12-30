# zephel01/Abyss

⭐ 104 · Cuda · MIT · 推送 2026-12-29 · [GitHub](https://github.com/zephel01/Abyss) · [官网](https://huggingface.co/zephel01) · 个人维护

**消费级 GPU 上运行 50-280 GB MoE 大模型的本地推理引擎**

面向单机 PC 的 MoE 模型推理引擎：将常用专家驻留 VRAM、次级专家放入固定 RAM、其余放在 NVMe SSD，并随对话按需搬运，使超出显存的模型可运行。提供浏览器聊天界面及 OpenAI/Anthropic 兼容 API，支持思考与工具调用。通过 setup 脚本检查硬件、编译引擎（或下载预编译版）、下载并校验 GGUF 模型；MIT 许可，支持 Linux 与 Windows 11。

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

- 专家分层存放于 VRAM/RAM/NVMe SSD 的卸载推理
- OpenAI 与 Anthropic 兼容 API 及浏览器聊天
- 支持 DeepSeek V4/V4.1 Flash、GLM-5.3-Flash、Qwen 系列等 GGUF 模型
- CUDA、ROCm 与 DGX Spark (ARM64) 后端

## 适用场景

- 在单张消费级 GPU 上本地运行超大 MoE 模型
- 本地起 OpenAI 兼容 API 供其他应用调用
- 按自身 VRAM/RAM 配置一键选择匹配的量化模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L23: Abyss is an inference engine for large mixture-of-experts (MoE) models on one PC. It keeps the most-used experts in
> L25: model larger than your GPU runs at usable speed. You get a browser chat and OpenAI- / Anthropic-compatible APIs, wi
> L124: 2. installs the Python packages into `.venv` and fetches llama.cpp's source at the pinned commit

## 星数曲线

```mermaid
xychart-beta
    title "zephel01/Abyss 星数(近 22 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 51 --> 108
    line [55, 56, 57, 58, 60, 61, 66, 72, 76, 79, 81, 82, 85, 88, 87, 88, 89, 90, 97, 100, 101, 104]
```

2026-12-01 55 → 2026-12-30 104（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `02d49ae7935b` · [字段定义](../../DATASET.md)*
