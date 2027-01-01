# williamkgmartin/ruskinfer

⭐ 5 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/williamkgmartin/ruskinfer) · [官网](https://pypi.org/project/ruskinfer/) · 个人维护

**低显存 MoE 推理引擎：在 6-8GB 显卡上服务 GGUF LoRA 模型**

面向本地/低端 GPU 场景的 MoE 推理服务引擎，是 FreeToken 的分支、作为 Ruskin 训练工具的配套服务运行时。核心机制：GGUF 权重中热行缓存进 RAM、专家按需流式加载，支持 hybrid/offload/fused 三种显存策略与 MTP/DSpark 投机解码；原生支持稠密与路由专家 LoRA 适配器，暴露 OpenAI 与 Anthropic 兼容 API，按 model 名称路由到适配器。限制：仅 Linux/WSL2 + NVIDIA GPU，仅测试列出的 Qwen4/Inkling 2/Qwen3.5 等架构，超过 RAM 的模型解码速度降至个位数 tok/s。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原生 GGUF LoRA 服务（稠密 + 路由专家适配器），经 OpenAI/Anthropic API 按 model 名路由
- PLE 热行 RAM 缓存与专家流式加载，自动在 6-80GB GPU 间选择 fused/hybrid/offload 策略
- 三种 serving preset（standard/fast/turbo）与 MTP 投机解码
- 预编译 wheel + CUDA 12/13 内核包，无需 nvcc 与本地编译

## 适用场景

- 在 8GB 显存笔记本上本地服务 Qwen4-35B-A3B 并挂载微调 LoRA
- 为 agent 工具（Claude Code/Cursor 等）提供本地 OpenAI 兼容端点
- 在 Google Colab 免费 T4/L4 上做 LoRA 服务与带宽基准测试

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **Low-VRAM Mixture-of-Experts (MoE) inference engine with native GGUF LoRA serving (dense and routed-expert adapters
> L5: **RuskInfer** (`ruskinfer`) is a fork of FreeToken built as the companion serving runtime for **Ruskin** (`ruskin`):
> L20: Requires **Linux** (or **WSL2**), **Python 3.11+**, and an **NVIDIA GPU (Turing `sm_75` through Blackwell `sm_120`,

## 星数曲线

```mermaid
xychart-beta
    title "williamkgmartin/ruskinfer 星数(近 3 点)"
    x-axis ["2026-12-25", "2026-12-31", "2027-01-01"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-25 4 → 2027-01-01 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `d239411ae106` · [字段定义](../../DATASET.md)*
