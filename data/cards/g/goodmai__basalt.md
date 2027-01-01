# goodmai/basalt

⭐ 56 · Swift · MIT · 推送 2026-12-31 · [GitHub](https://github.com/goodmai/basalt) · [官网](https://bas-alt.vercel.app) · 个人维护

**把 Mac 变成本地 LLM 服务器的纯 Swift 推理服务**

面向 Apple Silicon 的本地推理服务器：单个 Swift 二进制同时提供 OpenAI API、Anthropic API 与 MCP 三种接口，运行 Qwen、Gemma、DeepSeek、Llama、gpt-oss 等开源权重模型，基于 MLX/Metal，运行时无 Python。除推理外还提供量化、LoRA/PV-MACaQ 训练、多模型 compose 编排、Model X-Ray 权重观测工具与原生 macOS 应用，并带 86 种离线安全审计方法。模型检查点从 Hugging Face 或 ModelScope 获取，Anthropic 闭源模型不在其内。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 一个 Swift 二进制同时讲 OpenAI API、Anthropic API 与 MCP
- 基于 MLX/Metal 在 Apple Silicon 上运行，运行时无 Python、无云端依赖
- 内置量化、LoRA/PV-MACaQ 训练与多模型 compose 编排
- 86 种离线安全/对齐/可解释性审计方法（basalt bench report --audit）

## 适用场景

- 在 Mac 上起一个兼容 OpenAI/Anthropic 客户端的本地推理服务
- 让 Claude Code 等编码 agent 直连本地模型
- 对本地模型做量化与 LoRA 微调
- 对模型做离线安全与行为审计

## 场景标签

`推理引擎` `微调` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5: > Serve, train, quantize, compose and dissect open LLMs, VLMs, image/video/music DiTs, segmentation, neural TTS, ASR
> L52: **Five things in one repo:** a local inference server speaking OpenAI/Anthropic/MCP, universal any-to-any quantizat
> L49:  Open models basalt runs: Qwen, Gemma, Ornith, gpt-oss, DeepSeek, Llama

## 星数曲线

```mermaid
xychart-beta
    title "goodmai/basalt 星数(近 20 点)"
    x-axis ["2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 7 --> 60
    line [11, 16, 17, 18, 20, 21, 25, 27, 31, 35, 36, 40, 46, 48, 50, 51, 53, 54, 56, 56]
```

2026-12-06 11 → 2027-01-01 56（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `d7dcd4d9cdbb` · [字段定义](../../DATASET.md)*
