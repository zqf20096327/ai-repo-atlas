# unslothai/unsloth

⭐ 80,866 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/unslothai/unsloth) · [官网](https://unsloth.ai/docs) · 组织维护

**桌面应用：本地运行与微调 LLM 和扩散模型**

提供 Desktop 桌面应用、Studio Web UI 与 Core 代码版三种形态，用于本地运行和训练 LLM、扩散、决策、嵌入、音频模型，支持 GGUF/MLX/NVFP4/FP8 等格式。运行侧含 Agent 与工具调用（对接 Claude Code、Codex、MCP）、浏览器与计算机操作、沙箱限制、RAG 与网络搜索、局域网/远程 HTTPS 访问及 OpenAI 兼容 API。训练侧提供 LoRA/QLoRA/GRPO/DPO 等方法，README 声称训练速度提升 2 倍、显存占用减少 70%。提供安装包、脚本安装、Homebrew、winget、Docker 镜像与免费训练 Notebook。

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

- 三种形态：Desktop 桌面应用、Studio Web UI、Core 代码版
- 训练方法覆盖 LoRA/QLoRA/GRPO/DPO/全参微调/预训练/RL
- unsloth start 命令将 Claude Code、Codex 等代理接入本地模型
- 提供 GGUF/NVFP4/FP8 等格式的导出与部署，及 OpenAI 兼容 API

## 适用场景

- 在本地电脑上运行 GGUF/MLX 等格式的开源模型
- 用 Notebook 在云端免费微调模型后导出部署
- 把本地模型通过 OpenAI 兼容 API 接入 Claude Code、Codex 等代理工具
- 从 PDF/CSV/DOCX 构建微调数据集

## 场景标签

`微调` `强化学习` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L6: Unsloth is the first desktop app to run and train models.
> L111: Unsloth can be used in three ways: **Unsloth Desktop**, the desktop app; **Unsloth Studio**, the web UI; or **Unsl
> L86: * **Fine-tuning:** Train LLMs, diffusion, decision, TTS, and embedding models 2× faster with 70% less VRAM with no 

## 星数曲线

```mermaid
xychart-beta
    title "unslothai/unsloth 星数(近 26 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 78279 --> 81101
    line [78917, 78514, 79193, 79293, 79333, 79393, 79446, 79500, 79563, 79620, 79699, 79746, 79792, 79843, 79904, 79987, 80099, 80250, 80310, 80380, 80431, 80501, 80571, 80637, 80695, 80866]
```

2026-11-02 78,917 → 2026-12-05 80,866（+1,949）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `7eceb2389ff8` · [字段定义](../../DATASET.md)*
