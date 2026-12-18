# zephel01/Abyss

⭐ 85 · Cuda · MIT · 推送 2026-12-17 · [GitHub](https://github.com/zephel01/Abyss) · [官网](https://huggingface.co/zephel01) · 个人维护

**在单张消费级 GPU 上运行 50-280 GB MoE 大模型的本地推理引擎**

Abyss 是面向单机的 MoE 大模型推理引擎：将专家权重按热度分层放置于 VRAM、锁定 RAM 与 NVMe SSD，并随对话动态迁移，使超出显存的模型可运行。提供浏览器聊天界面与 OpenAI/Anthropic 兼容 API，支持 thinking 与工具调用。通过 setup 脚本选择按 PC 规格命名的 GGUF 文件，自动下载、校验 SHA-256 并针对 GPU 编译；无编译器时可下载预构建引擎（RTX 30/40/50）。支持 Linux 与 Windows 11，MIT 许可。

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

- 专家分层卸载：VRAM + pinned RAM + NVMe SSD，随对话动态搬运
- OpenAI/Anthropic 兼容 API 与浏览器聊天，支持 thinking 与工具调用
- 按 GPU/RAM 规格一键 setup：下载 GGUF、校验哈希、针对 GPU 编译引擎
- 支持 CUDA、ROCm（AMD HIP）与 DGX Spark，并提供 CPU 车道校准工具

## 适用场景

- 消费级显卡本地运行 DeepSeek/GLM/Qwen 等 50-280 GB MoE 模型
- 本地起 OpenAI 兼容 API 供其他应用接入
- 无网络依赖的私有化聊天部署

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L23: Abyss is an inference engine for large mixture-of-experts (MoE) models on one PC. It keeps the most-used experts in
> L25: model larger than your GPU runs at usable speed. You get a browser chat and OpenAI- / Anthropic-compatible APIs, wi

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `1d3244269210` · [字段定义](../../DATASET.md)*
