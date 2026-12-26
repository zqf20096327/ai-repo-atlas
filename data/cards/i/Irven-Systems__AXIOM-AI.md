# Irven-Systems/AXIOM-AI

⭐ 21 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Irven-Systems/AXIOM-AI) · [官网](http://irven-systems.github.io/AXIOM-AI/) · 个人维护

**给开发者在本地检查模型/数据/硬件并做训练、推理与评估的平台**

本地优先的 CLI/浏览器平台，围绕“训练前检查”组织：检查模型文件与 Hugging Face 仓库、校验清洗 JSONL 数据集、读取 CPU/RAM/GPU/VRAM 并给出模型适配估算、生成可保存的 LoRA/QLoRA 训练计划、通过 AXIOM Engine 或 Ollama 做本地推理（含嵌入与重排序）、离线评估预测与检索排序并提供基线回归门控。提供权限默认拒绝的 MCP 服务器供 AI agent 调用，支持 8 种 agent 工作负载的量化优化配置。处于 beta，训练计划为估算值。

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

- 训练前检查链路：模型检查、数据集校验清洗、硬件适配估算
- AXIOM Engine 本地推理，支持 Llama/Mistral/Qwen2/Qwen3 与 CPU/CUDA/ROCm/Metal/XPU 设备
- MCP 服务器提供权限化默认拒绝工具供 AI agent 使用
- 离线评估支持文本指标、Recall@k/MRR@k/MAP@k/nDCG@k、Brier/log loss/ECE 与基线对比

## 适用场景

- 训练前评估 7B/13B 模型在我的 RAM/VRAM 上是否装得下
- 在 CI 中用数据集校验作为门控，清洗重复与非法行
- 本地跑 LoRA 微调并用统一客户端在多个 LLM 提供方间切换
- 给本地 AI agent 暴露权限受限的 MCP 工具集

## 场景标签

`微调` `推理引擎` `MLOps` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L13: Inspect models, clean datasets, read your hardware, plan training, run local inference, and let AI agents use all o
> L23: Most AI projects fail early for boring reasons: the model does not fit, the dataset has broken rows, or the setup i
> L116: |**MCP server**|Permissioned, default-deny tools for AI agents|`axiom mcp serve`|

## 星数曲线

```mermaid
xychart-beta
    title "Irven-Systems/AXIOM-AI 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-26"]
    y-axis "stars" 20 --> 27
    line [26, 25, 22, 21, 21]
```

2026-12-04 26 → 2026-12-26 21（-5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `f7117c87eb09` · [字段定义](../../DATASET.md)*
