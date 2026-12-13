# affifuddin-hazam/ghost-infer

⭐ 276 · Rust · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/affifuddin-hazam/ghost-infer) · 个人维护

**消费级 NVIDIA GPU 上的本地 GGUF 模型推理服务器与桌面应用**

单个 Rust 程序，在 NVIDIA 显卡上运行 GGUF 模型，提供 OpenAI 兼容的 /v1/chat/completions 服务器（含流式与工具调用），并附带 Windows 桌面应用：可读写文件的 Agent、语音通话（TTS/ASR 同卡运行）、界面中英文切换，以及夜间将聊天事实训练进 LoRA 适配器的实验性功能。针对单用户单显卡场景设计：MoE 模型专家驻留 RAM、常用专家缓存进 GPU；支持投机解码。Windows 提供安装包，源码构建需 CUDA toolkit 的 NVRTC；桌面应用仅 Windows。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容服务器，流式与工具调用，客户端无需改动
- MoE 大模型超显存运行：专家驻留 RAM、按需缓存进 GPU
- 精确投机解码（lookup 与 --draft 小模型）
- 桌面应用含文件 Agent、语音通话与夜间 LoRA 学习（实验性，源码构建）

## 适用场景

- 在没有数据中心级显卡的本地机器上运行 30B+ 级别 MoE 模型
- 为编辑器插件、聊天应用和 agent harness 提供本地 OpenAI 兼容后端
- 通过桌面应用让模型读写本地文件并执行命令
- 与可朗读应答的语音伴侣进行通话

## 场景标签

`语音合成` `语音识别` `微调` · 领域:内容生成

## 证据(README 行号)

> L8:  One small Rust program that runs GGUF models on an NVIDIA card, serves an OpenAI-compatible API,
> L81: An OpenAI-compatible `/v1/chat/completions` with streaming and tool calls, so editor plugins, chat apps and agent
> L86:  Instead of Python, pip packages, a CUDA toolkit and Docker: one 3.8 MB file with two dependencies that starts a se

## 星数曲线

```mermaid
xychart-beta
    title "affifuddin-hazam/ghost-infer 星数(近 20 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-13"]
    y-axis "stars" 210 --> 282
    line [216, 237, 239, 241, 242, 244, 246, 258, 261, 264, 268, 271, 273, 272, 273, 271, 272, 274, 276, 276]
```

2026-11-14 216 → 2026-12-13 276（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `b8b19efa7ebd` · [字段定义](../../DATASET.md)*
