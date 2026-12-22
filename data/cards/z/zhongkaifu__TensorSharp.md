# zhongkaifu/TensorSharp

⭐ 719 · C# · BSD-3-Clause · 推送 2026-12-21 · [GitHub](https://github.com/zhongkaifu/TensorSharp) · [官网](https://tensorsharp.ai) · 个人维护 · 中文 README

**.NET 本地 GGUF 模型推理引擎与 agent 运行时**

面向 .NET 11 的本地 GGUF 模型推理引擎：一个引擎同时提供 CLI、浏览器聊天界面、兼容 Ollama/OpenAI/Anthropic 的 HTTP API，并可嵌入自有 .NET 应用；另派生 TensorAgent 桌面/iPhone 应用。后端覆盖托管 C# CPU 内核与 CUDA、Metal、Vulkan 原生加速，支持文本与推理、多模态输入、embedding、图像/视频生成、个人知识库（BM25 + 可选语义检索）以及 17 个内置 Agent Skills。服务器默认无内置认证与 TLS，README 提示置于防火墙或 HTTPS 反代之后。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单引擎提供 CLI、浏览器聊天与 Ollama/OpenAI/Anthropic 兼容 API 四种使用方式
- CPU（C# 内核）与 CUDA/Metal/Vulkan 原生后端，默认连续批处理与分页 Radix 前缀共享 KV cache
- 支持文本/多模态/扩散/图像/视频/音频（Whisper 转录、Kokoro 合成）多类模型家族
- TensorSharp.AgentHost 提供 17 个内置技能、代码工具与有界子 agent 委派

## 适用场景

- 在 Windows/macOS/Linux 本地运行 GGUF 大模型并通过 API 提供服务
- 为 .NET 应用嵌入本地 LLM 推理能力
- 搭建带文件/文档工作流与技能系统的本地 agent 环境
- 在 iPhone/iPad 或桌面端进行本地聊天与多模态生成

## 场景标签

`推理引擎` `视频生成` `语音识别` `多模态` · 领域:内容生成

## 证据(README 行号)

> L7: **TensorSharp is a .NET 11 inference engine for local GGUF models and supported Safetensors checkpoints.** Run it on
> L9: Current source covers text and reasoning, multimodal input, embeddings, image generation/editing, video with audio, 
> L24: - **Agent Skills and code tools.** `TensorSharp.AgentHost` adds file, shell and document workflows. The 17 bundled 

## 星数曲线

```mermaid
xychart-beta
    title "zhongkaifu/TensorSharp 星数(近 16 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-22"]
    y-axis "stars" 678 --> 722
    line [681, 682, 684, 686, 687, 685, 686, 690, 693, 707, 714, 715, 717, 718, 719, 719]
```

2026-11-23 681 → 2026-12-22 719（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `07f8ec5b25d1` · [字段定义](../../DATASET.md)*
