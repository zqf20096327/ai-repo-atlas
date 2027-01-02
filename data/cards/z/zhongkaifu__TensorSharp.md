# zhongkaifu/TensorSharp

⭐ 745 · C# · BSD-3-Clause · 推送 2027-01-01 · [GitHub](https://github.com/zhongkaifu/TensorSharp) · [官网](https://tensorsharp.ai) · 个人维护

**面向 .NET 开发者的本地 GGUF 模型推理引擎与 Agent 运行时**

TensorSharp 是一个 .NET 11 推理引擎，支持本地 GGUF 模型及部分 Safetensors 权重，通过 CLI、浏览器聊天、Ollama/OpenAI/Anthropic 兼容 API 或嵌入 .NET 应用使用。覆盖文本与推理、多模态输入、嵌入、图像/视频生成、个人知识库（本地 BM25 默认检索）与带代码工具的 Agent Skills。后端支持 C# CPU 内核与 CUDA、Metal、Vulkan。提供自包含 CLI/服务端发行包与 TensorAgent 桌面/移动应用安装包；从源码构建需 .NET 11 SDK、CMake 3.20+ 及对应 GPU 工具链。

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

- 一个引擎提供 CLI、浏览器聊天与 Ollama/OpenAI/Anthropic 兼容 API 多种接口
- 支持 CUDA/Metal/Vulkan 原生加速后端与纯 C# CPU 后端
- 持续批处理、Radix 前缀共享 KV 缓存默认开启，支持投机解码与多 GPU
- 内置 17 个 Agent Skills，知识库默认 BM25 检索、可选 GGUF 嵌入语义搜索

## 适用场景

- 在 Windows/macOS/Linux 本地运行 GGUF 模型并通过 API 供程序调用
- 在 .NET 应用中嵌入 LLM 推理能力
- 本地搭建带文件上传与引用溯源的个人知识库问答
- 用内置技能运行带文件、shell 与文档工作流的代码 Agent

## 场景标签

`推理引擎` `文档问答` `编码 Agent` `视频生成` · 领域:编码与开发

## 证据(README 行号)

> L10: **TensorSharp is a .NET 11 inference engine for local GGUF models and supported Safetensors checkpoints.** Run it o
> L19: - **Local models, several interfaces.** One engine for CLI use, browser chat and Ollama/OpenAI/Anthropic-compatible
> L28: - **Agent Skills and code tools.** `TensorSharp.AgentHost` adds file, shell and document workflows. The 17 bundled 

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `3b8a0860f5d4` · [字段定义](../../DATASET.md)*
