# Irven-Systems/AXIOM-AI

⭐ 21 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/Irven-Systems/AXIOM-AI) · [官网](http://irven-systems.github.io/AXIOM-AI/) · 个人维护

**本地优先的 AI 模型与数据工作台：训练前检查模型、数据与硬件**

AXIOM 是一个本地优先的 CLI/浏览器工具，用于在训练前检查模型文件夹与 Hugging Face 仓库、校验并清洗 JSONL 数据集、读取本机 CPU/RAM/GPU 并生成硬件感知的训练计划，支持 LoRA/QLoRA 微调、本地文本生成、嵌入与重排序、离线评测与回归门控，并通过默认拒绝权限的 MCP server 让 AI agent 安全调用这些能力。提供 pip、APT、安装脚本与 Docker 多种安装方式。README 声明产品处于 beta，计划结果为估算值，实际效果取决于模型、数据与硬件。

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

- 数据集校验/清洗可作 CI 门禁，非零退出码标记无效行
- AXIOM Engine 直接在 PyTorch 上运行 Llama/Mistral/Qwen2/Qwen3 文本模型，提供嵌入与重排序
- 8 种 agent 工作负载画像选择量化方案并生成运行时 bundle
- OpenAI 兼容本地端点与令牌保护的移动端 bridge

## 适用场景

- 在占用 GPU 前先估算 7B/13B 模型能否装进本机内存
- 清洗和校验训练用 JSONL 数据集并去重
- 本地运行推理、生成嵌入与重排序，不依赖云端
- 给 AI agent 提供带权限控制的 MCP 工具集

## 场景标签

`模型评测` `微调` `推理引擎` `模型量化` · 领域:评测与运维

## 证据(README 行号)

> L104: |**Models**|Inspect local folders, analyze Hugging Face repos without downloading weights, keep a registry|`axiom 
> L108: |**AXIOM Engine**|Direct local inference, text embeddings, and cross-encoder reranking; no Ollama needed|`axiom en
> L116: |**MCP server**|Permissioned, default-deny tools for AI agents|`axiom mcp serve`|

## 星数曲线

```mermaid
xychart-beta
    title "Irven-Systems/AXIOM-AI 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 20 --> 27
    line [26, 25, 22, 21, 21]
```

2026-12-04 26 → 2026-12-12 21（-5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `5a8890a47232` · [字段定义](../../DATASET.md)*
