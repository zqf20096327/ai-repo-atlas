# unslothai/unsloth

⭐ 84,951 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/unslothai/unsloth) · [官网](https://unsloth.ai) · 组织维护

**本地运行与训练 LLM/扩散模型的桌面应用套件**

Unsloth 提供三种使用形态：桌面应用、Web UI 与代码库，用于在本地运行和训练模型。运行侧支持 GGUF、MLX、NVFP4 等格式及 LLM、图像/视频扩散、TTS、嵌入等多类模型，提供 OpenAI 兼容 API、远程/LAN 访问、Web 搜索与 RAG；训练侧提供微调（LoRA、QLoRA、GRPO、DPO 等）、数据集构建与模型导出。安装覆盖 Windows/macOS/Linux，另有 Docker 镜像与免费训练 Notebook。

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

- 本地运行与训练 LLM、扩散、决策、嵌入、视频和音频模型
- 支持 LoRA、QLoRA、GRPO、DPO、RL 等微调方式并可导出 GGUF 等格式
- 通过 OpenAI 兼容 API 提供服务，可接入 Claude Code、Codex 等 agent
- 支持 NVIDIA/AMD/Intel GPU、CPU 与 Vulkan 后端及多 GPU

## 适用场景

- 在没有云端 API 的本地环境运行大模型
- 用自己的数据微调模型并导出部署
- 把本地模型接入 Claude Code/Codex 等 agent 工具
- 从 PDF/CSV/DOCX 构建训练数据集

## 场景标签

`微调` `强化学习` `图像生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L4: Unsloth is the first desktop app to run and train models.
> L115: Unsloth can be used in three ways: **Unsloth Desktop**, the desktop app; **Unsloth Studio**, the web UI; or **Unsl
> L74: * Run and train LLMs, MLX, GGUF, NVFP4, FP8, diffusion, decision, embedding, video and audio models: Qwen4, DeepSee

## 星数曲线

```mermaid
xychart-beta
    title "unslothai/unsloth 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 79491 --> 85447
    line [79987, 80099, 80250, 80310, 80380, 80431, 80501, 80571, 80637, 80695, 80866, 81165, 81630, 82180, 82954, 83231, 83500, 83715, 83892, 84118, 84273, 84468, 84601, 84706, 84774, 84890, 84951]
```

2026-11-24 79,987 → 2026-12-23 84,951（+4,964）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `facf83ba186e` · [字段定义](../../DATASET.md)*
