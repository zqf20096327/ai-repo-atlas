# rikkurea-boop/DataForge

⭐ 12 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/rikkurea-boop/DataForge) · [官网](https://rikkurea-boop.github.io/DataForge/) · 个人维护

**给开发者用的本地训练数据准备与微调桌面工具**

桌面应用与 CLI 一体：将本地杂乱文件（文本、Markdown、字幕、SFT 格式）经质量检查与人工审校后导出训练集；训练 LoRA 适配器、提取对比 steering 向量、分片编辑 safetensors 权重；对比评估后导出 GGUF 或 HuggingFace Merged 模型。计算可在本地（MPS/CUDA/CPU）或用户自己的 Google Colab（OAuth 或 .ipynb）执行；桌面核心仅用 Python 标准库，重依赖留在用户外部环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地文件摄取→QA 审校→导出数据集的完整流程，含 SQLite 血缘记录
- LoRA 训练、对比 steering 向量提取与 32 MiB 分块的 O(1)-RAM 权重手术
- 导出 GGUF（Ollama/llama.cpp）或 HuggingFace Merged（MLX/CTranslate2）
- 随附 AGENTS.md 与 --json CLI/RPC 接口，供外部编码 agent 操作

## 适用场景

- 把本地杂乱文档整理成经人工审校的 SFT 训练集
- 在单工作站或自己的 Colab 上训练 LoRA 并导出 GGUF
- 在低内存机器上分片修改 safetensors 检查点
- 让外部 coding agent 通过 JSON 接口驱动微调流程

## 场景标签

`微调` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L10: **DataForge** is a desktop app and CLI for preparing training datasets, fine-tuning and steering open-weight models
> L26: - **Fine-tuning & steering:** Train LoRA adapters (CausalLM and Seq2Seq), extract contrastive steering vectors, and

## 星数曲线

```mermaid
xychart-beta
    title "rikkurea-boop/DataForge 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-23", "2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 13
    line [3, 4, 5, 9, 10, 9, 10, 11, 12, 12]
```

2026-12-03 3 → 2027-01-01 12（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `3673b322d2bb` · [字段定义](../../DATASET.md)*
