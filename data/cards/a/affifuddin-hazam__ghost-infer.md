# affifuddin-hazam/ghost-infer

⭐ 278 · Rust · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/affifuddin-hazam/ghost-infer) · 个人维护 · 中文 README

**面向消费级 NVIDIA GPU 的本地 LLM 推理运行时与桌面端**

单个 Rust 二进制的本地 LLM 推理引擎：在消费级 NVIDIA GPU 上运行 GGUF 模型，针对单人单卡单模型场景调优。核心机制包括 MoE 专家驻留 RAM/热门专家 GPU 缓存的分层放置、tensor core 长上下文加速、精确投机解码（lookup 与 draft 模型）。提供 OpenAI 兼容 /v1 API 服务器与仅限 Windows 的桌面应用（文件 Agent、语音通话、中英文界面、夜间 LoRA 记忆训练）。Windows 提供安装包，Linux 从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MoE 模型专家驻留 RAM、GPU 缓存高频专家，8 GB 卡可运行 16.8 GB 模型
- OpenAI 兼容 /v1/chat/completions，支持流式与 tool calls
- 精确投机解码：结果与普通 greedy 解码文本一致
- 单文件 3.8 MB、无 Python/Docker 依赖，首次启动现场编译 GPU 代码

## 适用场景

- 在消费级 NVIDIA 显卡上本地运行 GGUF 大模型
- 给编辑器插件、chat 应用或 agent 框架提供本地 OpenAI 兼容 API
- 桌面端让模型读写本地文件并执行命令完成编码任务
- 用中文或英文界面与本地模型对话

## 场景标签

`推理引擎` `微调` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L7:  Fast local LLM inference for the GPU you already have.
> L83: An OpenAI-compatible `/v1/chat/completions` with streaming and tool calls, so editor plugins, chat apps and agent
> L90: One 3.8 MB file with two Rust dependencies: no Python, no Docker. It compiles its GPU code for your card on first

## 星数曲线

```mermaid
xychart-beta
    title "affifuddin-hazam/ghost-infer 星数(近 17 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-17"]
    y-axis "stars" 238 --> 281
    line [241, 242, 244, 246, 258, 261, 264, 268, 271, 273, 272, 273, 271, 272, 274, 276, 278]
```

2026-11-18 241 → 2026-12-17 278（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `29e77e40c873` · [字段定义](../../DATASET.md)*
