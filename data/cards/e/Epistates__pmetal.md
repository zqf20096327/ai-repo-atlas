# Epistates/pmetal

⭐ 339 · Rust · NOASSERTION · 推送 2026-11-30 · [GitHub](https://github.com/Epistates/pmetal) · [官网](https://pmetal.io) · 个人维护

**Apple Silicon 本地 LLM 训练推理框架，Rust 编写**

PMetal 是面向 Apple Silicon 的 Rust 框架，通过 MLX 与自有 Metal 内核的统一张量运行时，在 Mac 的 GPU 和 Neural Engine 上进行 LoRA 家族（LoRA/QLoRA/DoRA 等）微调、推理与服务。同一套 job spec 生成 CLI、TUI、桌面应用（Tauri+Svelte）、MCP server、Python 绑定与 Rust SDK 五类入口。服务器同时提供 OpenAI、Anthropic Messages 与 Ollama 原生三套 API，支持多 LoRA 热切换、GGUF 量化与多 Mac 集群 RDMA。限定 macOS 14+、Apple Silicon 平台，无 Python/CUDA 依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LoRA 全家族微调：LoRA/QLoRA/DoRA/rsLoRA/LoRA+ 及 PiSSA/OLoRA/LoftQ 初始化，适配器与 PEFT 布局互通
- 一套服务端提供 OpenAI/Anthropic/Ollama 三类 API，支持多 LoRA 热切换与连续批处理
- 整模型跑在 Neural Engine（int8/LUT 权重）与动态 ANE 训练路径
- 多 Mac 集群：Thunderbolt 5 RDMA/JACCL 探测与 SSD 层流式推理

## 适用场景

- 在 Mac 上本地微调并部署自己的 LoRA 适配器
- 本地起一个 OpenAI/Ollama 兼容的推理服务器
- 给 Claude Code/Claude Desktop 挂 61 个训练推理 MCP 工具
- 多台 Mac 组网做大模型训练与推理

## 场景标签

`微调` `推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L11: PMetal trains and runs large language models on the Mac's GPU and Neural Engine, with no Python or CUDA in the loop
> L78: |`serve`|OpenAI-, Anthropic-, and Ollama-compatible server with live multi-LoRA adapters and cluster endpoints|
> L144: PyO3 bindings, one abi3 wheel for CPython 3.11 and later (macOS 14+, Apple Silicon). Every `pmetal` command is a t

## 星数曲线

```mermaid
xychart-beta
    title "Epistates/pmetal 星数(近 12 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-15", "2026-11-16", "2026-11-20", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 329 --> 340
    line [331, 330, 332, 333, 334, 333, 334, 336, 337, 338, 339, 339]
```

2026-11-02 331 → 2026-12-05 339（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `b727456c569c` · [字段定义](../../DATASET.md)*
