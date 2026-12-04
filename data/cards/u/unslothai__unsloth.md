# unslothai/unsloth

⭐ 80,695 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/unslothai/unsloth) · [官网](https://unsloth.ai/docs) · 组织维护

**本地运行与训练 LLM/扩散模型的桌面应用与框架**

Unsloth 提供三种使用形态：Desktop 桌面应用、Studio Web UI、Core 代码库，用于本地运行和微调 LLM、扩散、TTS、嵌入等模型，覆盖 GGUF/MLX 格式与多种 Qwen、Gemma、DeepSeek 等模型。训练方面支持 LoRA/QLoRA/GRPO/DPO 等方法，并可导出 GGUF、FP8 等格式部署。运行方面提供 OpenAI 兼容 API、RAG、agent 接入（Claude Code/Codex/MCP）与远程访问。安装覆盖 Windows/macOS/Linux，另有 Docker 镜像与免费 Colab 风格 notebooks。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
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

- Desktop/Studio/Core 三种形态：桌面应用、Web UI、Python 代码库
- 支持 LoRA、QLoRA、GRPO、DPO、预训练等微调方法并可导出 GGUF/FP8 等格式
- unsloth start 一条命令将 Claude Code、Codex 等 agent 接入本地模型
- 支持 NVIDIA/AMD/Intel GPU、CPU 与 Vulkan 后端，提供 Docker 镜像

## 适用场景

- 在本地桌面运行 GGUF/MLX 格式的开源模型进行对话
- 用 LoRA/QLoRA/GRPO 微调自己的模型并导出部署
- 把本地模型接入 Claude Code、Codex 等 agent 工具
- 通过 OpenAI 兼容 API 或 LAN/远程 HTTPS 访问本地模型

## 场景标签

`微调` `强化学习` `模型训练` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L6: Unsloth is the first desktop app to run and train models.
> L76: * Run and train LLMs, MLX, GGUF, diffusion, decision, embedding, audio models: Qwen3.8, GLM-5.3-Flash, Kimi K3, Qwe
> L112: Unsloth can be used in three ways: **Unsloth Desktop**, the desktop app; **Unsloth Studio**, the web UI; or **Unsl

## 星数曲线

```mermaid
xychart-beta
    title "unslothai/unsloth 星数(近 26 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 78296 --> 80913
    line [78868, 78917, 78514, 79193, 79293, 79333, 79393, 79446, 79500, 79563, 79620, 79699, 79746, 79792, 79843, 79904, 79987, 80099, 80250, 80310, 80380, 80431, 80501, 80571, 80637, 80695]
```

2026-11-01 78,868 → 2026-12-04 80,695（+1,827）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `ae16acecc3b8` · [字段定义](../../DATASET.md)*
