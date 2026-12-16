# zhongkaifu/TensorSharp

⭐ 717 · C# · BSD-3-Clause · 推送 2026-12-15 · [GitHub](https://github.com/zhongkaifu/TensorSharp) · [官网](https://tensorsharp.ai) · 个人维护 · 中文 README

**.NET 本地 GGUF 大模型推理引擎与 Agent 运行时**

面向 .NET 生态的本地 GGUF 模型推理引擎，支持文本/推理、多模态输入、嵌入、图像/视频生成、音频识别合成与 Agent Skills（含代码工具）。提供 CLI、浏览器聊天界面、Ollama/OpenAI/Anthropic 兼容 HTTP API 四种使用方式，后端覆盖托管 C# CPU 内核与 CUDA/Metal/Vulkan 原生加速，内置连续批处理、分页 Radix KV cache 与投机解码。Releases 提供自包含二进制，也可从源码构建；服务器默认无认证与 TLS。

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

- 一个引擎提供 CLI、浏览器聊天与 Ollama/OpenAI/Anthropic 兼容 API
- CPU 内核及 CUDA/Metal/Vulkan 原生加速后端，支持多 GPU
- 内置 17 个 Agent Skills，支持文件/Shell/文档工作流与子 Agent 委派
- 个人知识集合：BM25 默认检索，可选 GGUF 嵌入语义搜索

## 适用场景

- 在 Windows/macOS/Linux 本地运行 GGUF 与部分 Safetensors 模型
- 通过 OpenAI 兼容 API 将本地模型接入现有应用
- 在 .NET 应用中嵌入 LLM 推理能力
- 本地个人知识库的引用式问答与文档检索

## 场景标签

`推理引擎` `视频生成` `语义搜索` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: **TensorSharp is a .NET 11 inference engine for local GGUF models and supported Safetensors checkpoints.** Run it on
> L9: Current source covers text and reasoning, multimodal input, embeddings, image generation/editing, video with audio, 
> L16: - **Local models, several interfaces.** One engine for CLI use, browser chat and Ollama/OpenAI/Anthropic-compatible

## 星数曲线

```mermaid
xychart-beta
    title "zhongkaifu/TensorSharp 星数(近 15 点)"
    x-axis ["2026-11-17", "2026-11-19", "2026-11-25", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16"]
    y-axis "stars" 677 --> 720
    line [680, 681, 682, 684, 686, 687, 685, 686, 690, 693, 707, 714, 715, 717, 717]
```

2026-11-17 680 → 2026-12-16 717（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `2f3a5e18bc7e` · [字段定义](../../DATASET.md)*
