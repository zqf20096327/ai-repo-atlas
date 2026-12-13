# Epistates/pmetal

⭐ 342 · Rust · NOASSERTION · 推送 2026-12-08 · [GitHub](https://github.com/Epistates/pmetal) · [官网](https://pmetal.io) · 个人维护

**Apple Silicon 上的本地 LLM 训练、推理与服务框架**

用 Rust 编写的 Apple Silicon 框架，在 Mac GPU 与神经引擎上运行大语言模型的微调、推理与服务，不依赖 Python 或 CUDA。单一任务规格生成 CLI、TUI、桌面应用、MCP 服务器（62 工具）、Python 绑定与 Rust SDK 六种界面。支持 LoRA 家族微调、GGUF/MLX 量化、OpenAI/Anthropic/Ollama 兼容服务器、推测解码与多 Mac 集群。硬件限定 Apple Silicon，`serve`/`mcp` 需从源码构建时开启 feature。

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

- LoRA/QLoRA/DoRA 等全家桶微调，适配器与 PEFT 布局互通
- 一个服务器同时提供 OpenAI、Anthropic Messages 与 Ollama 原生三套 API，支持多 LoRA 热切换
- 整模型跑在神经引擎（ANE），支持 int8/LUT 量化权重与动态训练路径
- Thunderbolt 5 RDMA 多 Mac 集群与 SSD 层流式推理

## 适用场景

- 在 Mac 上本地微调开源模型并直接部署服务
- 通过 OpenAI 兼容 API 在局域网内提供本地推理
- 用桌面应用或 TUI 管理训练与推理任务
- 多台 Mac 组建集群跑超大 MoE 模型

## 场景标签

`微调` `推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L9: **Powdered Metal**: fine-tuning, inference and serving for Apple Silicon, written in Rust.
> L11: PMetal trains and runs large language models on the Mac's GPU and Neural Engine, with no Python or CUDA in the loop
> L78: |`serve`|OpenAI-, Anthropic-, and Ollama-compatible server with live multi-LoRA adapters and cluster endpoints|

## 星数曲线

```mermaid
xychart-beta
    title "Epistates/pmetal 星数(近 13 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-20", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 331 --> 343
    line [332, 333, 334, 333, 334, 336, 337, 338, 339, 340, 341, 342, 342]
```

2026-11-14 332 → 2026-12-13 342（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `78ef9eab1a61` · [字段定义](../../DATASET.md)*
