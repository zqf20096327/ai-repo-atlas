# goodmai/basalt

⭐ 48 · Swift · MIT · 推送 2026-12-22 · [GitHub](https://github.com/goodmai/basalt) · [官网](https://bas-alt.vercel.app) · 个人维护

**把 Mac 变成本地 LLM 服务器的 Swift 推理服务，兼容 OpenAI/Anthropic API**

基于 MLX 与 Metal 的 Apple Silicon 本地推理服务器：单个 Swift 二进制提供 OpenAI API、Anthropic API 与 MCP 三种接口，并带原生 macOS 应用。功能覆盖开放权重模型的加载运行（Qwen、Gemma、DeepSeek、Llama 等）、量化、LoRA 训练、多模型 compose 编排、模型可观测工具及本地管理面板。运行时无需 Python，默认不依赖云端。限 Apple Silicon 平台，经 MIT 许可发布，可经 Homebrew 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 Swift 6.4 二进制同时提供 OpenAI API、Anthropic API 与 MCP 接口
- 运行时无 Python，模型推理使用原生 Metal 内核
- 支持量化、LoRA/PV-MACaQ 训练与多模型 compose 编排
- 提供 Model X-Ray 模型可观测工具与本地 Web 管理面板

## 适用场景

- 在 Apple Silicon Mac 上本地运行开放权重大模型
- 让 Claude Code 等客户端指向本地模型服务
- 本地进行模型量化与 LoRA 训练实验

## 场景标签

`推理引擎` `模型量化` `微调` · 领域:训练与推理

## 证据(README 行号)

> L5: > Serve, train, quantize, compose and dissect open LLMs, VLMs, image/video/music DiTs, segmentation, neural TTS, ASR
> L50:  Runs open-weight models on Apple Silicon. Logit-verified families below; verified packs live in huggingface.co/goo
> L52: **Five things in one repo:** a local inference server speaking OpenAI/Anthropic/MCP, universal any-to-any quantizat

## 星数曲线

```mermaid
xychart-beta
    title "goodmai/basalt 星数(近 14 点)"
    x-axis ["2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 8 --> 51
    line [11, 16, 17, 18, 20, 21, 25, 27, 31, 35, 36, 40, 46, 48]
```

2026-12-06 11 → 2026-12-23 48（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `07af86742392` · [字段定义](../../DATASET.md)*
