# unslothai/unsloth

⭐ 81,630 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/unslothai/unsloth) · [官网](https://unsloth.ai) · 组织维护

**运行与训练本地 LLM 及扩散模型的桌面应用**

Unsloth 提供三种形态：Desktop 桌面应用、Studio Web UI 与 Core 代码库，用于在本地运行和微调 LLM、扩散、决策、嵌入、音频等模型，支持 LoRA/QLoRA/GRPO/DPO 等训练方式与 GGUF 等导出格式。通过 OpenAI 兼容 API 提供服务，可经 `unsloth start` 将 Claude Code、Codex 等 agent 接入本地模型，并带 RAG、网页搜索、沙箱与远程 HTTPS 部署能力。Windows/macOS/Linux 提供安装包，另有 Docker 镜像与 pip 安装路径。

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

- 本地运行与微调 LLM、扩散、TTS、嵌入等模型，支持 LoRA/QLoRA/GRPO/DPO/FP8
- OpenAI 兼容 API 服务，`unsloth start` 一条命令接入 Claude Code/Codex 等 agent
- 支持 GGUF/MLX 格式与 Vulkan/CPU 后端，覆盖 NVIDIA/AMD/Intel GPU
- 提供 Docker 镜像、Cloudflare HTTPS 远程访问与反向代理部署配置

## 适用场景

- 在本地桌面运行和对话开源 LLM
- 用自己的数据微调模型并导出 GGUF 部署
- 把本地模型接入 Claude Code 等 agent 工具链
- 通过 Web UI 或局域网/远程 HTTPS 提供模型服务

## 场景标签

`微调` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L4: Unsloth is the first desktop app to run and train models.
> L84: * **Fine-tuning:** Train LLMs, diffusion, decision, TTS, and embedding models 2× faster with 70% less VRAM with no 
> L109: Unsloth can be used in three ways: **Unsloth Desktop**, the desktop app; **Unsloth Studio**, the web UI; or **Unsl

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `954a83ca43a5` · [字段定义](../../DATASET.md)*
