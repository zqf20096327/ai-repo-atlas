# unslothai/unsloth

⭐ 85,745 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/unslothai/unsloth) · [官网](https://unsloth.ai) · 组织维护

**本地运行与微调 LLM/扩散模型的桌面应用与训练库**

提供三种使用形态：Unsloth Desktop 桌面应用、Unsloth Studio Web UI、Unsloth Core 代码库，用于本地运行与训练 LLM、扩散、TTS、embedding 等模型。运行侧包含推理内核、MoE offloading、OpenAI 兼容 API、RAG/搜索、agent 接入（Claude Code、Codex、MCP）与远程/LAN 访问；训练侧支持 LoRA/QLoRA、GRPO、DPO、RL 等，宣称 2× 速度与 70% VRAM 降低，并可导出 GGUF 等格式。支持 Windows/Linux/macOS，提供安装包、脚本、Docker、Homebrew、winget 与 pip 安装路径。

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

- 本地运行与微调 LLM、扩散、TTS、embedding、视频等多类模型
- 支持 LoRA、QLoRA、GRPO、DPO、RL、FP8 等训练方法
- OpenAI 兼容 API，可通过 unsloth start 将本地模型接入 Claude Code、Codex 等 agent
- 提供 Docker 镜像、免费 Colab 类 Notebook 与多平台安装包

## 适用场景

- 在本地 GPU 上运行 GGUF/MLX 等格式的开源模型
- 用 LoRA/GRPO 等方法微调自己的模型并导出部署
- 把本地模型一键接入 Claude Code/Codex 作为编程 agent 后端
- 通过 Web UI 或 OpenAI 兼容 API 在局域网/远程使用本地模型

## 场景标签

`微调` `强化学习` `推理引擎` · 领域:训练与推理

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `251ddd7fa46d` · [字段定义](../../DATASET.md)*
