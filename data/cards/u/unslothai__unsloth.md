# unslothai/unsloth

⭐ 81,165 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/unslothai/unsloth) · [官网](https://unsloth.ai) · 组织维护

**运行与训练 LLM 及扩散模型的桌面应用**

Unsloth Desktop 是一款本地桌面应用，用于运行和训练 LLM、GGUF、MLX、扩散、TTS、嵌入等模型。提供三种形态：Desktop 桌面应用、Studio web UI、Core 代码库。支持 LoRA/QLoRA/GRPO/DPO 等训练方式与 GGUF/FP8 等导出格式，可经 OpenAI 兼容 API 提供服务，并通过 unsloth start 命令将 Claude Code、Codex 等 agent 连接至本地模型。覆盖 Windows/macOS/Linux/WSL，支持多 GPU 与 Vulkan 后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.9 天,年发版 59,408 位贡献者
- 涨星:近 1 天 **+79**(自 20261016 起算)
- 安装:pypi 包 `unsloth` 月下载 885,608
- 平台:WINDOWS / MACOS / LINUX · 协议:OPENAI-API / MCP

## 能力要点

- 本地运行与训练 LLM、GGUF、MLX、扩散、TTS、嵌入模型
- unsloth start 一条命令连接 Claude Code/Codex 等 agent 到本地模型
- OpenAI 兼容 API、RAG、网页搜索与 Cloudflare HTTPS 远程访问
- 支持 LoRA、QLoRA、GRPO、DPO、预训练及 GGUF/FP8 导出

## 适用场景

- 在本地桌面运行 GGUF/MLX 模型并与文件、PDF 交互
- 微调开源模型后导出 GGUF 部署
- 把本地模型接入 Claude Code/Codex 等 agent 工作流
- 通过 web UI 或 API 在局域网/远程访问本地模型

## 场景标签

`图像生成` `微调` `模型量化` `强化学习` · 领域:内容生成

## 证据(README 行号)

> L4: Unsloth is the first desktop app to run and train models.
> L74: * Run and train LLMs, MLX, GGUF, NVFP4, FP8, diffusion, decision, embedding, audio models: Qwen4, Qwen3.8, GLM-5.3-
> L84: * **Fine-tuning:** Train LLMs, diffusion, decision, TTS, and embedding models 2× faster with 70% less VRAM with no 

## 星数曲线

```mermaid
xychart-beta
    title "unslothai/unsloth 星数(近 26 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 78249 --> 81430
    line [78514, 79193, 79293, 79333, 79393, 79446, 79500, 79563, 79620, 79699, 79746, 79792, 79843, 79904, 79987, 80099, 80250, 80310, 80380, 80431, 80501, 80571, 80637, 80695, 80866, 81165]
```

2026-11-06 78,514 → 2026-12-06 81,165（+2,651）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `891137de4991` · [字段定义](../../DATASET.md)*
