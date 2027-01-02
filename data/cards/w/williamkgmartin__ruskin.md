# williamkgmartin/ruskin

⭐ 23 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/williamkgmartin/ruskin) · [官网](https://pypi.org/project/ruskin/) · 个人维护

**在 8GB GPU 上直接从 GGUF 微调 35B–397B MoE 大模型的 QLoRA 训练器**

Ruskin 是一个直接读取 GGUF 的 QLoRA 训练工具，冻结基座保持原量化并在 GPU 上按需反量化，仅训练 LoRA 适配器；启动时对 GPU、内存、PCIe 带宽与磁盘测速，自动在 GPU VRAM→pinned RAM→page cache→NVMe 之间流式调度专家。支持 JSONL/Parquet/hf 数据集与多种对话 schema，训练完成导出 adapter.safetensors 与 GGUF LoRA，可在 RuskInfer 与 llama.cpp 加载。要求 Linux/WSL2、Python 3.11+、NVIDIA GPU 及 PyTorch/Triton 等依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 直接从 GGUF 量化权重训练 LoRA，基座按需反量化为 BF16
- 硬件感知自动规划（ruskin plan/bench）跨 VRAM/RAM/NVMe 流式调度专家
- 导出的 GGUF LoRA 兼容 RuskInfer 与上游 llama.cpp
- 提供 Colab T4/L4 笔记本与 Docker compose 构建路径

## 适用场景

- 在消费级笔记本 GPU 上微调大型 MoE 模型
- 用自有 JSONL 对话/指令数据做 SFT 并导出 GGUF 适配器
- 在 Google Colab 免费额度上复现训练流程

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L6: **Fine-tune 35B–397B Mixture-of-Experts models directly from GGUF on a 6–8 GB laptop GPU or Google Colab.**
> L8: **Ruskin** (`ruskin`) is a direct-GGUF QLoRA trainer for Mixture-of-Experts models including **Qwen4-35B-A3B**, **In
> L110: - **Supported MoE architectures** (see docs/MODELS.md for adapted modules and recipes):

## 星数曲线

```mermaid
xychart-beta
    title "williamkgmartin/ruskin 星数(近 8 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1 --> 25
    line [3, 15, 16, 18, 20, 21, 23, 23]
```

2026-12-24 3 → 2027-01-02 23（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `e0c8f9d1d0e5` · [字段定义](../../DATASET.md)*
