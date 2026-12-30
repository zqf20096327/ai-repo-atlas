# Irven-Systems/Kriya-AI

⭐ 21 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/Irven-Systems/Kriya-AI) · [官网](http://irven-systems.github.io/Kriya-AI/) · 组织维护

**本地优先的模型训练前检查与训练/推理/评测 CLI 平台**

面向在本地机器上做模型工作的用户，提供训练前检查与后续工作流：检查模型文件夹与 Hugging Face 仓库、校验清洗 JSONL 数据集、读取本机 CPU/RAM/GPU/VRAM 并估算模型适配、生成可保存的硬件感知训练计划（LoRA/QLoRA 微调需额外安装 extras）、本地推理（自研 Engine 或 Ollama）、嵌入与重排序、BM25 知识库、离线评测与回归门禁。以 CLI、浏览器 Control Center 和 MCP server 三种入口提供，beta 阶段，计划仅为估算。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 模型/数据/硬件三项训练前检查：inspect、JSONL 校验清洗、系统信息与适配估算
- KRIYA Engine 直接在 PyTorch 上运行 Llama/Mistral/Qwen2/Qwen3 文本模型，支持 safetensors 与完整 GGUF
- Ollama 服务控制与 GGUF 搜索安装转换（转换需本地 llama.cpp）
- 离线评测：token F1、Recall@k/MRR@k/nDCG@k、Brier/log loss/ECE，可与基线对比门禁回归

## 适用场景

- 训练前确认模型在本机 RAM/VRAM 上放得下
- 在 CI 中用 dataset validate 拦截损坏的 JSONL 数据行
- 通过 CLI 或浏览器界面做本地推理、嵌入与重排序
- 对预测结果做离线打分并与基线对比控制回归

## 场景标签

`模型评测` `微调` `推理引擎` `MLOps` · 领域:评测与运维

## 证据(README 行号)

> L13: Inspect models, clean datasets, read your hardware, plan training, run local inference, and let AI agents use all o
> L27: |Inspect model folders and Hugging Face repos|Fit estimates for your RAM and VRAM|LoRA fine-tuning|
> L116: |**MCP server**|Permissioned, default-deny tools for AI agents|`kriya mcp serve`|

## 星数曲线

```mermaid
xychart-beta
    title "Irven-Systems/Kriya-AI 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-30"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-12-28 21 → 2026-12-30 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `28f4e7e948b9` · [字段定义](../../DATASET.md)*
