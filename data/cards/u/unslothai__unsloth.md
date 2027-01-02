# unslothai/unsloth

⭐ 86,243 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/unslothai/unsloth) · [官网](https://unsloth.ai) · 组织维护

**本地运行与训练 LLM/扩散模型的桌面应用，含 Web UI 与代码库**

Unsloth 提供三种形态：Desktop 桌面应用、Studio Web UI 与 Core 代码库，用于本地运行和训练模型。运行侧支持 GGUF、MLX、NVFP4、FP8 等格式的 LLM、扩散、嵌入、TTS 等模型，提供自定义内核推理、OpenAI 兼容 API、Web 搜索与 RAG；训练侧提供 LoRA/QLoRA/GRPO/DPO 等微调路径并支持导出部署。README 声明支持 Windows/Linux/macOS 与 NVIDIA/AMD/Intel GPU、CPU 及 Vulkan 后端，桌面应用需通过安装脚本、包管理器或 Docker 部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.9 天,年发版 59,408 位贡献者
- 涨星:近 1 天 **+79**(自 20261016 起算)
- 安装:pypi 包 `unsloth` 月下载 885,608
- 平台:WINDOWS / MACOS / LINUX · 协议:OPENAI-API / MCP

## 能力要点

- 本地运行与训练 LLM、扩散、决策、嵌入、视频、音频模型
- 微调支持 LoRA、QLoRA、GRPO、DPO、FP8 并导出 GGUF 等格式
- OpenAI 兼容 API 与远程/局域网访问（HTTPS、Cloudflare、反向代理）
- unsloth start 一条命令将 Claude Code/Codex 等 agent 接入本地模型

## 适用场景

- 在没有云服务的情况下本地运行开源模型对话与图像生成
- 用自己的数据集微调模型并导出 GGUF 部署
- 把本地模型接到 Claude Code/Codex 等 agent 工具上使用

## 场景标签

`微调` `推理引擎` `图像生成` `强化学习` · 领域:内容生成

## 证据(README 行号)

> L4: Unsloth is the first desktop app to run and train models.
> L115: Unsloth can be used in three ways: **Unsloth Desktop**, the desktop app; **Unsloth Studio**, the web UI; or **Unsl
> L240: uv pip install unsloth --torch-backend=auto

## 星数曲线

```mermaid
xychart-beta
    title "unslothai/unsloth 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 80141 --> 86797
    line [80695, 80866, 81165, 81630, 82180, 82954, 83231, 83500, 83715, 83892, 84118, 84273, 84468, 84601, 84706, 84774, 84890, 84951, 85044, 85113, 85205, 85317, 85443, 85745, 85971, 86243, 86243]
```

2026-12-04 80,695 → 2027-01-02 86,243（+5,548）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `dbf2e4f77c81` · [字段定义](../../DATASET.md)*
