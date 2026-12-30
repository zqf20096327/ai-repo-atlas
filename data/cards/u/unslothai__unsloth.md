# unslothai/unsloth

⭐ 85,745 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/unslothai/unsloth) · [官网](https://unsloth.ai) · 组织维护

**本地运行与微调 LLM 及扩散模型的桌面应用**

提供桌面应用、Web UI（Studio）与代码库（Core）三种形态，支持本地运行与训练 LLM、扩散、TTS、嵌入等模型，导出 GGUF、NVFP4、FP8 等格式；训练路径涵盖 LoRA、QLoRA、GRPO、DPO 与强化学习，并从 PDF/CSV/DOCX 构建数据集。以 OpenAI 兼容 API 提供服务，可接入 Claude Code、Codex 等 agent。支持 Windows、Linux、WSL 与 macOS，支持 NVIDIA、AMD、Intel GPU、CPU 与 Vulkan 后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.9 天,年发版 59,408 位贡献者
- 涨星:近 1 天 **+79**(自 20261016 起算)
- 安装:pypi 包 `unsloth` 月下载 885,608
- 平台:WINDOWS / MACOS / LINUX · 协议:OPENAI-API / MCP

## 能力要点

- 本地运行与微调 LLM、扩散、决策、TTS、嵌入模型，支持 LoRA/QLoRA/GRPO/DPO
- 通过 unsloth start 一条命令将 Claude Code、Codex 等 agent 接入本地模型
- OpenAI 兼容 API 服务，支持 LAN 与 Cloudflare HTTPS 远程访问
- 提供 Kaggle/Colab 免费训练 notebook

## 适用场景

- 在没有云端服务的情况下本地运行和微调开源模型
- 把本地模型作为 Claude Code、Codex 等 agent 的后端
- 将微调后的模型导出为 GGUF 等格式部署
- 通过 Web UI 在局域网或远程设备上使用本地模型

## 场景标签

`微调` `强化学习` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L4: Unsloth is the first desktop app to run and train models.
> L74: * Run and train LLMs, MLX, GGUF, NVFP4, FP8, diffusion, decision, embedding, video and audio models: Qwen4, DeepSee
> L115: Unsloth can be used in three ways: **Unsloth Desktop**, the desktop app; **Unsloth Studio**, the web UI; or **Unsl

## 星数曲线

```mermaid
xychart-beta
    title "unslothai/unsloth 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 79977 --> 86269
    line [80501, 80571, 80637, 80695, 80866, 81165, 81630, 82180, 82954, 83231, 83500, 83715, 83892, 84118, 84273, 84468, 84601, 84706, 84774, 84890, 84951, 85044, 85113, 85205, 85317, 85443, 85745]
```

2026-12-01 80,501 → 2026-12-30 85,745（+5,244）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `4b809b5663e9` · [字段定义](../../DATASET.md)*
