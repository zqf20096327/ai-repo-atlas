# zhongkaifu/TensorSharp

⭐ 742 · C# · BSD-3-Clause · 推送 2026-12-31 · [GitHub](https://github.com/zhongkaifu/TensorSharp) · [官网](https://tensorsharp.ai) · 个人维护 · 中文 README

**.NET 本地 GGUF 推理引擎与 Agent 运行时，提供 CLI/网页/API 多入口**

面向 .NET 开发者与本地模型使用者的推理引擎：读取 GGUF 模型与部分 Safetensors 权重，覆盖文本、多模态输入、嵌入、图像/视频生成、语音识别与合成等模态。提供 CLI、浏览器聊天、Ollama/OpenAI/Anthropic 兼容 HTTP API 四种使用方式，可嵌入 .NET 应用；后端按平台在 Metal/CUDA/Vulkan/CPU 间选择，支持连续批处理、前缀共享 KV 缓存与投机解码。附带 TensorAgent 桌面/移动应用与 17 个内置 Agent 技能；服务器默认无认证与 TLS，需自行置于反代之后。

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
- 支持 Metal/CUDA/Vulkan/CUDA 多后端与纯 C# CPU 内核（无原生依赖）
- 连续批处理、Radix 前缀共享 KV 缓存默认开启，支持投机解码与多 GPU
- TensorAgent 桌面应用与 17 个内置 Agent 技能（文件/shell/文档工作流）

## 适用场景

- 在 Windows/macOS/Linux 本地运行 GGUF 大模型并通过 API 接入自己的应用
- 需要嵌入 .NET 程序的本地推理能力
- 本地搭建多模态生成（图像/视频/语音）服务
- 用个人知识集合做带引用定位的本地文档问答

## 场景标签

`推理引擎` `文档问答` `多模态` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L10: **TensorSharp is a .NET 11 inference engine for local GGUF models and supported Safetensors checkpoints.** Run it o
> L12: Current source covers text and reasoning, multimodal input, embeddings, image generation/editing, video with audio,
> L28: - **Agent Skills and code tools.** `TensorSharp.AgentHost` adds file, shell and document workflows. The 17 bundled 

## 星数曲线

```mermaid
xychart-beta
    title "zhongkaifu/TensorSharp 星数(近 18 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 680 --> 747
    line [685, 686, 690, 693, 707, 714, 715, 717, 718, 719, 722, 724, 732, 735, 738, 740, 742, 742]
```

2026-12-03 685 → 2027-01-01 742（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `81f545c70c46` · [字段定义](../../DATASET.md)*
