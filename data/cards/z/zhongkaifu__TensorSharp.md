# zhongkaifu/TensorSharp

⭐ 719 · C# · BSD-3-Clause · 推送 2026-12-19 · [GitHub](https://github.com/zhongkaifu/TensorSharp) · [官网](https://tensorsharp.ai) · 个人维护 · 中文 README

**.NET 本地 GGUF 推理引擎，提供 CLI/Web/移动端与兼容 API**

面向 .NET 11 的本地 GGUF 模型推理引擎，支持 Windows/macOS/Linux/iOS，通过 CLI、浏览器聊天、Ollama/OpenAI/Anthropic 兼容 HTTP API 使用，也可嵌入自有 .NET 应用。后端涵盖托管 C# CPU 内核与 CUDA/Metal/Vulkan。源码覆盖文本、多模态输入、嵌入、图像/视频生成、个人知识集合（本地 BM25，可选 GGUF 嵌入）及带代码工具的 Agent Skills。Releases 提供自包含二进制包，也可从源码构建；服务器无内置认证与 TLS，需置于防火墙或认证反向代理之后。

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

- Ollama/OpenAI/Anthropic 兼容 API 与浏览器聊天界面
- CUDA/Metal/Vulkan/CPU 多后端，支持连续批处理与分页 Radix KV 缓存
- 17 个内置 Agent Skills，支持子代理委派与 find-skills 安装
- TensorAgent 桌面/移动应用，44 条目模型目录带内存与下载过滤

## 适用场景

- 在本地通过 CLI 或浏览器聊天运行 GGUF 模型
- 为自有应用提供 OpenAI/Ollama 兼容的本地推理 API
- 用个人知识集合对上传文档做带引文的问答
- 在 iPhone/iPad/Mac/Windows 上使用本地聊天与技能应用

## 场景标签

`推理引擎` `聊天机器人` `视频生成` · 领域:对话与助手

## 证据(README 行号)

> L7: **TensorSharp is a .NET 11 inference engine for local GGUF models and supported Safetensors checkpoints.** Run it on
> L23: - **Agent Skills and code tools.** `TensorSharp.AgentHost` adds file, shell and document workflows. The 17 bundled 
> L63: Host the same model as a server: a browser chat at <http://localhost:5000> plus Ollama-, OpenAI- and Anthropic-comp

## 星数曲线

```mermaid
xychart-beta
    title "zhongkaifu/TensorSharp 星数(近 16 点)"
    x-axis ["2026-11-20", "2026-11-25", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 678 --> 722
    line [681, 682, 684, 686, 687, 685, 686, 690, 693, 707, 714, 715, 717, 718, 719, 719]
```

2026-11-20 681 → 2026-12-19 719（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `8933b6ff52f1` · [字段定义](../../DATASET.md)*
