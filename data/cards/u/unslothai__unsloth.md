# unslothai/unsloth

⭐ 84,468 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/unslothai/unsloth) · [官网](https://unsloth.ai) · 组织维护

**本地运行与训练 LLM/扩散模型的桌面应用**

Unsloth 提供三种形态：Desktop 桌面应用、Studio 网页 UI 与 Core 代码库，用于本地运行和微调 LLM、扩散、决策、嵌入、音频等模型，支持 GGUF、MLX、NVFP4、FP8 等格式导出。运行侧含自定义内核推理、MCP/工具调用、沙箱、RAG、OpenAI 兼容 API 与 LAN/远程访问；训练侧支持 LoRA、QLoRA、GRPO、DPO 等方法，并提供 Kaggle/Colab 免费笔记本。限制包括远程暴露需管理密码、Windows Core 安装需先装 torchao。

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

- 本地运行与训练 LLM、扩散、决策、嵌入、音频模型
- 微调支持 LoRA/QLoRA/GRPO/DPO/FP8，导出 GGUF/NVFP4/FP8
- 通过 unsloth start 一条命令将 Claude Code、Codex 等接入本地模型
- 支持 NVIDIA/AMD/Intel GPU、CPU 与 Vulkan 后端，多 GPU 设置

## 适用场景

- 在本地电脑运行和微调开源 LLM 或扩散模型
- 把本地模型作为 Claude Code/Codex 等 Agent 的后端
- 通过网页 UI 或 OpenAI 兼容 API 在局域网/远程提供模型服务
- 用免费笔记本在 Kaggle/Colab 上完成训练数据集到部署流程

## 场景标签

`微调` `模型量化` `强化学习` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L74: * Run and train LLMs, MLX, GGUF, NVFP4, FP8, diffusion, decision, embedding, audio models: Qwen4, Qwen3.8, GLM-5.3-
> L85: * **Fine-tuning:** Train LLMs, diffusion, decision, TTS, and embedding models 2× faster with 70% less VRAM with no 
> L115: Unsloth can be used in three ways: **Unsloth Desktop**, the desktop app; **Unsloth Studio**, the web UI; or **Unsl

## 星数曲线

```mermaid
xychart-beta
    title "unslothai/unsloth 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 79274 --> 84940
    line [79746, 79792, 79843, 79904, 79987, 80099, 80250, 80310, 80380, 80431, 80501, 80571, 80637, 80695, 80866, 81165, 81630, 82180, 82954, 83231, 83500, 83715, 83892, 84118, 84273, 84468]
```

2026-11-19 79,746 → 2026-12-18 84,468（+4,722）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `a9d48f7e51b7` · [字段定义](../../DATASET.md)*
