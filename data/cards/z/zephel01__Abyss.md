# zephel01/Abyss

⭐ 90 · Cuda · MIT · 推送 2026-12-23 · [GitHub](https://github.com/zephel01/Abyss) · [官网](https://huggingface.co/zephel01) · 个人维护 · 中文 README

**单张消费级 GPU 上分层加载运行 50-280 GB MoE 大模型的推理引擎**

面向单 PC 的 MoE 模型推理引擎：把常用专家驻留 VRAM、次常用放入锁定内存、其余留在 NVMe SSD 并按对话需求搬运，使超出显存容量的模型以可用速度运行。提供浏览器聊天界面与 OpenAI/Anthropic 兼容 API，支持 thinking 与 tool calls。提供按 GPU/内存规格命名的自有 GGUF 量化文件与一键 setup 脚本（拉取源码、编译引擎、校验 SHA-256），另有校准、检查与基准工具。支持 CUDA、ROCm/HIP 与 DGX Spark；无编译器时可下载预编译引擎。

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

- 专家分层加载：VRAM + 锁定内存 + NVMe SSD 三级分布
- 浏览器聊天与 OpenAI/Anthropic 兼容 API，含 thinking 与 tool calls
- 按 PC 规格命名的自有 GGUF（如 16G64G），一条命令完成下载与配置
- 可选 drafter（DFlash 2 / NextN / MTP）与 QSA indexer 加速长上下文

## 适用场景

- 在 12-32 GB 显存的消费级 GPU 上本地运行超大 MoE 模型
- 本地起服务后用 OpenAI 兼容 API 接入自己的应用
- AMD 显卡（ROCm/HIP）或 DGX Spark 上运行本地 LLM

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L23: Abyss is an inference engine for large mixture-of-experts (MoE) models on one PC. It keeps the most-used experts in
> L25: model larger than your GPU runs at usable speed. You get a browser chat and OpenAI- / Anthropic-compatible APIs, wi
> L124: 2. installs the Python packages into `.venv` and fetches llama.cpp's source at the pinned commit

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `224df77fa3ca` · [字段定义](../../DATASET.md)*
