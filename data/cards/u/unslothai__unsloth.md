# unslothai/unsloth

⭐ 84,273 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/unslothai/unsloth) · [官网](https://unsloth.ai) · 组织维护

**在本地桌面运行与微调 LLM、扩散模型的应用**

提供 Desktop、Studio（Web UI）与 Core（代码库）三种形态，覆盖模型运行、推理、微调与导出部署。支持 GGUF、MLX、NVFP4 等格式，微调方式包括 LoRA、QLoRA、GRPO、DPO、预训练与强化学习；推理侧提供自定义内核与 MoE offloading，并可通过 OpenAI 兼容 API 对外提供服务。提供 `unsloth start` 命令将本地模型接入 Claude Code、Codex 等 agent，含沙箱文件访问限制、RAG、局域网/远程 HTTPS 访问与密码管理。安装覆盖 Windows/macOS/Linux 的安装包、脚本、Homebrew、Winget 与 Docker 镜像。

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

- 三种形态：Desktop 桌面应用、Studio Web UI、Core 代码库
- 微调支持 LoRA/QLoRA/GRPO/DPO/预训练/强化学习，可导出 GGUF 等格式
- unsloth start 一条命令接入 Claude Code、Codex、VSCode 等 agent
- Docker 镜像含 NVIDIA 专用与 AMD ROCm 版本，支持 Cloudflare HTTPS 远程访问

## 适用场景

- 在本地桌面运行和对话开源大模型
- 用自己的数据微调 LLM/扩散/TTS/嵌入模型并导出部署
- 把本地模型作为 Claude Code、Codex 等 agent 的后端
- 通过局域网或 HTTPS 远程访问自托管模型服务

## 场景标签

`微调` `模型训练` `强化学习` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L4: Unsloth is the first desktop app to run and train models.
> L74: * Run and train LLMs, MLX, GGUF, NVFP4, FP8, diffusion, decision, embedding, audio models: Qwen4, Qwen3.8, GLM-5.3-
> L115: Unsloth can be used in three ways: **Unsloth Desktop**, the desktop app; **Unsloth Studio**, the web UI; or **Unsl

## 星数曲线

```mermaid
xychart-beta
    title "unslothai/unsloth 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 79242 --> 84730
    line [79699, 79746, 79792, 79843, 79904, 79987, 80099, 80250, 80310, 80380, 80431, 80501, 80571, 80637, 80695, 80866, 81165, 81630, 82180, 82954, 83231, 83500, 83715, 83892, 84118, 84273]
```

2026-11-18 79,699 → 2026-12-17 84,273（+4,574）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `88259885c5ac` · [字段定义](../../DATASET.md)*
