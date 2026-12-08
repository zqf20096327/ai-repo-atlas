# unslothai/unsloth

⭐ 82,180 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/unslothai/unsloth) · [官网](https://unsloth.ai) · 组织维护

**本地运行与训练 LLM/扩散模型的桌面应用**

Unsloth 提供桌面应用（Desktop）、Web UI（Studio）与代码库（Core）三种形态，用于本地运行和微调 LLM、扩散、决策、嵌入、音频等模型，支持 GGUF/MLX/NVFP4/FP8 等格式导出。运行侧包含 Agent 工具调用、浏览器与计算机操作、搜索与 RAG、局域网/远程 HTTPS 访问及 OpenAI 兼容 API；训练侧提供 LoRA、QLoRA、GRPO、DPO 等方法，并给出 Notebook 示例。安装覆盖 Windows/macOS/Linux，提供 Docker 镜像与源码构建路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.9 天,年发版 59,408 位贡献者
- 涨星:近 1 天 **+79**(自 20261016 起算)
- 安装:pypi 包 `unsloth` 月下载 885,608
- 平台:WINDOWS / MACOS / LINUX · 协议:OPENAI-API / MCP

## 能力要点

- 桌面/Web UI/代码库三种使用形态
- 通过 unsloth start 一条命令将 Claude Code、Codex 等 agent 接入本地模型
- 支持 LoRA/QLoRA/GRPO/DPO/FP8 等训练方式与 GGUF 等格式导出
- 支持 NVIDIA/AMD/Intel GPU、CPU 及 Vulkan 后端

## 适用场景

- 在本地桌面运行 GGUF/MLX 模型并通过 API 供其他工具调用
- 将 Claude Code/Codex 等 agent 连接到本地模型使用
- 用 Notebook 微调 LLM/TTS/嵌入模型并导出部署
- 从 PDF/CSV/DOCX 构建训练数据集

## 场景标签

`微调` `强化学习` `图像生成` `RAG` · 领域:内容生成

## 证据(README 行号)

> L4: Unsloth is the first desktop app to run and train models.
> L74: * Run and train LLMs, MLX, GGUF, NVFP4, FP8, diffusion, decision, embedding, audio models: Qwen4, Qwen3.8, GLM-5.3-
> L113: ## 📥 Install

## 星数曲线

```mermaid
xychart-beta
    title "unslothai/unsloth 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 78950 --> 81873
    line [79193, 79293, 79333, 79393, 79446, 79500, 79563, 79620, 79699, 79746, 79792, 79843, 79904, 79987, 80099, 80250, 80310, 80380, 80431, 80501, 80571, 80637, 80695, 80866, 81165, 81630, 81630]
```

2026-11-08 79,193 → 2026-12-08 81,630（+2,437）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `ac8254384438` · [字段定义](../../DATASET.md)*
