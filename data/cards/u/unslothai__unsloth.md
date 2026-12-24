# unslothai/unsloth

⭐ 85,044 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/unslothai/unsloth) · [官网](https://unsloth.ai) · 组织维护

**本地运行与微调 LLM/扩散模型的桌面应用与训练库**

提供三种使用形态：Unsloth Desktop 桌面应用、Unsloth Studio Web UI、Unsloth Core 代码库。功能覆盖本地运行与训练 LLM、GGUF/MLX/扩散/嵌入/音频等模型，导出 GGUF 等格式，微调支持 LoRA、QLoRA、GRPO、DPO 等方法；提供 OpenAI 兼容 API、LAN/远程访问、RAG 与工具调用。通过 `unsloth start` 命令将本地模型接入 Claude Code、Codex 等 agent。桌面版提供 Windows/macOS/Linux 安装包，Core 通过 pip 安装。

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

- 本地运行与训练 LLM、扩散、决策、嵌入、视频与音频模型
- 微调支持 RL、LoRA、QLoRA、GRPO、DPO、FP8 等方法
- OpenAI 兼容 API 与 LAN/远程 HTTPS 访问
- unsloth start 一条命令接入 Claude Code/Codex 等 agent

## 适用场景

- 在本地 GPU/CPU 上运行 GGUF 等格式的大模型
- 对自有数据集做 LoRA/GRPO 微调并导出部署
- 把本地模型作为 Claude Code、Codex 等编码 agent 的后端
- 通过 Web UI 或 API 在局域网/远程设备上访问本地模型

## 场景标签

`微调` `强化学习` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L4: Unsloth is the first desktop app to run and train models.
> L85: * **Fine-tuning:** Train LLMs, diffusion, decision, TTS, and embedding models 2× faster with 70% less VRAM with no 
> L115: Unsloth can be used in three ways: **Unsloth Desktop**, the desktop app; **Unsloth Studio**, the web UI; or **Unsl

## 星数曲线

```mermaid
xychart-beta
    title "unslothai/unsloth 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 79605 --> 85538
    line [80099, 80250, 80310, 80380, 80431, 80501, 80571, 80637, 80695, 80866, 81165, 81630, 82180, 82954, 83231, 83500, 83715, 83892, 84118, 84273, 84468, 84601, 84706, 84774, 84890, 84951, 85044]
```

2026-11-25 80,099 → 2026-12-24 85,044（+4,945）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `a87d7e779683` · [字段定义](../../DATASET.md)*
