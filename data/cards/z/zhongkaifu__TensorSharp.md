# zhongkaifu/TensorSharp

⭐ 742 · C# · BSD-3-Clause · 推送 2026-12-31 · [GitHub](https://github.com/zhongkaifu/TensorSharp) · [官网](https://tensorsharp.ai) · 个人维护 · 中文 README

**.NET 本地 GGUF 大模型推理引擎，含 CLI、网页聊天与 API 服务**

面向 .NET 开发者的本地 GGUF 模型推理引擎与 Agent 运行时：通过 CLI、浏览器聊天界面、Ollama/OpenAI/Anthropic 兼容 HTTP API 或嵌入自有 .NET 应用运行文本、多模态、嵌入、图像/视频生成与语音模型。支持托管 C# CPU 内核及 CUDA/Metal/Vulkan 后端；内置连续批处理、Radix 前缀共享 KV cache、投机解码。附 TensorAgent 桌面/移动应用与 17 个内置 Agent 技能。服务器无内置认证，需自行置于防火墙或反代之后。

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

- 提供 Ollama/OpenAI/Anthropic 兼容的 HTTP API 与浏览器聊天界面
- 支持 CUDA、Metal、Vulkan 原生后端与纯 C# CPU 后端
- 默认启用连续批处理与 Radix 前缀共享 KV cache，支持投机解码与多 GPU
- 内置 17 个 Agent 技能，含文件、shell、文档工作流与子代理委托

## 适用场景

- 在本地或自建服务器上部署 GGUF 模型并提供 API 服务
- 在 .NET 应用中嵌入 LLM 推理能力
- 搭建本地个人知识库检索与聊天（BM25 默认，可选嵌入语义检索）
- 用本地 Agent 技能执行文档、代码等任务流程

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L10: **TensorSharp is a .NET 11 inference engine for local GGUF models and supported Safetensors checkpoints.** Run it o
> L19: - **Local models, several interfaces.** One engine for CLI use, browser chat and Ollama/OpenAI/Anthropic-compatible
> L26: - **Efficient serving.** Continuous batching and a paged, Radix prefix-shared KV cache are on by default. Speculati

## 星数曲线

```mermaid
xychart-beta
    title "zhongkaifu/TensorSharp 星数(近 18 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 680 --> 747
    line [685, 686, 690, 693, 707, 714, 715, 717, 718, 719, 722, 724, 732, 735, 738, 740, 742, 742]
```

2026-12-04 685 → 2027-01-02 742（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `817af8cf6cc8` · [字段定义](../../DATASET.md)*
