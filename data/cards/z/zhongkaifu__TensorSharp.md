# zhongkaifu/TensorSharp

⭐ 742 · C# · BSD-3-Clause · 推送 2026-12-29 · [GitHub](https://github.com/zhongkaifu/TensorSharp) · [官网](https://tensorsharp.ai) · 个人维护 · 中文 README

**.NET 本地 GGUF 大模型推理引擎与 Agent 运行时**

面向 .NET 开发者与本地部署用户的 LLM 推理引擎，读取 GGUF 模型及部分 Safetensors 权重，提供 CLI、浏览器聊天界面、TensorAgent 桌面/移动端应用，以及 Ollama/OpenAI/Anthropic 兼容的 HTTP API。支持 CPU（托管 C# 内核）与 CUDA/Metal/Vulkan 原生后端，内置连续批处理、Radix 前缀共享 KV 缓存、投机解码与多 GPU 放置。附带知识集合检索（BM25 默认）、Agent Skills、图像/视频/语音生成等能力，覆盖文本、多模态、嵌入、音频等模型家族。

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

- CLI/浏览器聊天/TensorAgent 应用/Ollama-OpenAI-Anthropic 兼容 API 四种接入方式
- 托管 C# CPU 内核与 CUDA/Metal/Vulkan 原生后端
- 连续批处理、Radix 前缀共享 KV 缓存与投机解码默认启用
- Agent Skills（17 个内置技能）与个人知识集合（BM25/可选 GGUF 嵌入检索）

## 适用场景

- 在 Windows/macOS/Linux 本地运行 GGUF 大模型并通过 API 程序化调用
- 在 iPhone/iPad/Mac/Windows 桌面端使用本地聊天与技能工具
- 为嵌入、图像生成、语音识别等任务加载对应模型家族
- 搭建多 GPU 投机解码的本地推理服务

## 场景标签

`推理引擎` `图像生成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L10: **TensorSharp is a .NET 11 inference engine for local GGUF models and supported Safetensors checkpoints.** Run it o
> L19: - **Local models, several interfaces.** One engine for CLI use, browser chat and Ollama/OpenAI/Anthropic-compatible
> L27: - **Agent Skills and code tools.** `TensorSharp.AgentHost` adds file, shell and document workflows. The 17 bundled 

## 星数曲线

```mermaid
xychart-beta
    title "zhongkaifu/TensorSharp 星数(近 18 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 680 --> 747
    line [687, 685, 686, 690, 693, 707, 714, 715, 717, 718, 719, 722, 724, 732, 735, 738, 740, 742]
```

2026-12-01 687 → 2026-12-30 742（+55）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `989896427849` · [字段定义](../../DATASET.md)*
