# zhongkaifu/TensorSharp

⭐ 742 · C# · BSD-3-Clause · 推送 2026-12-30 · [GitHub](https://github.com/zhongkaifu/TensorSharp) · [官网](https://tensorsharp.ai) · 个人维护

**.NET 本地 GGUF 模型推理引擎与 agent 运行时**

面向 .NET 开发者与本地模型用户的 LLM 推理引擎，支持 GGUF 模型与部分 Safetensors 权重，提供 CLI、浏览器聊天界面、Ollama/OpenAI/Anthropic 兼容 HTTP API 及 iPhone/iPad/Mac/Windows 的 TensorAgent 应用。功能覆盖文本与推理、多模态输入、嵌入、图像/视频生成、个人知识集合（默认 BM25，可选 GGUF 语义检索）及 Agent Skills 代码工具。提供自包含二进制包与源码构建两条路径，Windows 需要 .NET 11 SDK、CMake 3.20+ 与 GPU 工具链；服务器默认无内置认证或 TLS，需置于防火墙或 HTTPS 反代之后。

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

- 单一引擎提供 CLI、浏览器聊天与 Ollama/OpenAI/Anthropic 兼容 API
- CPU（C# 内核）与 CUDA/Metal/Vulkan 原生后端可选
- 持续批处理与分页 Radix 前缀共享 KV 缓存默认开启，支持投机解码与多 GPU
- TensorAgent 桌面/移动应用含本地聊天、附件、技能与多轨视频编辑

## 适用场景

- 在 Windows/macOS/Linux 本地运行 GGUF 模型进行推理与嵌入
- 为 .NET 应用嵌入 LLM 推理能力
- 本地管理个人文档知识集合并引用摘录
- 通过技能与代码工具执行文件、shell 与文档工作流

## 场景标签

`推理引擎` `聊天机器人` `视频生成` `语义搜索` · 领域:对话与助手

## 证据(README 行号)

> L10: **TensorSharp is a .NET 11 inference engine for local GGUF models and supported Safetensors checkpoints.** Run it o
> L19: - **Local models, several interfaces.** One engine for CLI use, browser chat and Ollama/OpenAI/Anthropic-compatible
> L27: - **Agent Skills and code tools.** `TensorSharp.AgentHost` adds file, shell and document workflows. The 17 bundled 

## 星数曲线

```mermaid
xychart-beta
    title "zhongkaifu/TensorSharp 星数(近 18 点)"
    x-axis ["2026-12-02", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 680 --> 747
    line [685, 686, 690, 693, 707, 714, 715, 717, 718, 719, 722, 724, 732, 735, 738, 740, 742, 742]
```

2026-12-02 685 → 2026-12-31 742（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `2f787f12757a` · [字段定义](../../DATASET.md)*
