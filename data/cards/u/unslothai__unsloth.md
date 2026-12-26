# unslothai/unsloth

⭐ 85,205 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/unslothai/unsloth) · [官网](https://unsloth.ai) · 组织维护

**本地运行并微调 LLM/扩散模型的桌面应用与训练框架**

提供三种使用形态：桌面应用（Desktop）、Web UI（Studio）与代码库（Core）。功能覆盖本地运行与训练 LLM、MLX、GGUF 及图像/视频扩散、TTS、嵌入模型；支持 LoRA、QLoRA、GRPO、DPO、强化学习等训练方式；以 OpenAI 兼容 API 提供模型服务；通过 unsloth start 命令将本地模型接入 Claude Code、Codex 等编码 agent；含 RAG、网页搜索、数据集构建（PDF/CSV/DOCX）与 GGUF/NVFP4/FP8 导出部署。安装方式含安装包、Homebrew、Winget、Docker 与 pip。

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

- 本地运行与训练 LLM、扩散、TTS、嵌入等多类模型
- OpenAI 兼容 API 服务与 LAN/远程 HTTPS 访问
- unsloth start 一条命令接入 Claude Code/Codex/VS Code 等 agent
- GGUF、NVFP4、FP8 等格式导出部署

## 适用场景

- 在本机微调并导出 GGUF 格式模型
- 将本地模型接入 Claude Code 等编码 agent 使用
- 通过 Web UI 在局域网或远程访问本地模型
- 从 PDF/CSV/DOCX 构建训练数据集

## 场景标签

`图像生成` `语音合成` `RAG` `微调` · 领域:内容生成

## 证据(README 行号)

> L4: Unsloth is the first desktop app to run and train models.
> L85: * **Fine-tuning:** Train LLMs, diffusion, decision, TTS, and embedding models 2× faster with 70% less VRAM with no 
> L92: Unsloth Start connects Claude Code, Codex and other agents to local models with one command.

## 星数曲线

```mermaid
xychart-beta
    title "unslothai/unsloth 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 79821 --> 85694
    line [80310, 80380, 80431, 80501, 80571, 80637, 80695, 80866, 81165, 81630, 82180, 82954, 83231, 83500, 83715, 83892, 84118, 84273, 84468, 84601, 84706, 84774, 84890, 84951, 85044, 85113, 85205]
```

2026-11-27 80,310 → 2026-12-26 85,205（+4,895）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `acfac46ec0a0` · [字段定义](../../DATASET.md)*
