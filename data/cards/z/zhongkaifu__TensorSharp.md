# zhongkaifu/TensorSharp

⭐ 690 · C# · BSD-3-Clause · 推送 2026-12-06 · [GitHub](https://github.com/zhongkaifu/TensorSharp) · [官网](https://tensorsharp.ai) · 个人维护 · 中文 README

**给 .NET 开发者的本地 GGUF 模型推理引擎与 Agent 运行时**

TensorSharp 是面向本地 GGUF 模型及部分 Safetensors 权重的 .NET 10 推理引擎，提供 CLI、浏览器聊天、Ollama/OpenAI 兼容 HTTP API 与可嵌入 .NET 应用的库形态，覆盖文本与推理、多模态输入、嵌入、图像/视频生成、语音识别合成及带代码工具的 Agent Skills（TensorSharp.AgentHost，含 17 个内置技能）。运行于 Windows/macOS/Linux/iOS，支持 C# CPU 内核与 CUDA/Metal/Vulkan 后端；连续批处理、分页 Radix KV 缓存默认开启。无 Docker 方式；服务器默认无认证与 TLS，文档建议置于防火墙或认证反代之后。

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

- 一个引擎提供 CLI、浏览器聊天与 Ollama/OpenAI 兼容 API 三种接口
- 支持托管 C# CPU 内核与 CUDA/Metal/Vulkan 原生加速后端
- AgentHost 提供 17 个内置技能及文件/shell/文档工作流
- 支持连续批处理、分页 Radix 前缀共享 KV 缓存、投机解码与多 GPU

## 适用场景

- 在本地通过 CLI 或浏览器聊天运行 GGUF 模型
- 为 .NET 应用嵌入本地 LLM 推理能力
- 通过兼容 API 让现有 Ollama/OpenAI 客户端接入本地模型
- 用 Agent Skills 执行文件、shell 与文档工作流

## 场景标签

`推理引擎` `视频生成` `语音识别` `多模态` · 领域:内容生成

## 证据(README 行号)

> L7: **TensorSharp is a .NET 10 inference engine for local GGUF models and supported Safetensors checkpoints.** Run it on
> L9: Current source covers text and reasoning, multimodal input, embeddings, image generation/editing, video with audio, 
> L63: Host the same model as a server: a browser chat at <http://localhost:5000> plus Ollama- and OpenAI-compatible APIs.

## 星数曲线

```mermaid
xychart-beta
    title "zhongkaifu/TensorSharp 星数(近 16 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-19", "2026-11-25", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-06", "2026-12-07"]
    y-axis "stars" 615 --> 696
    line [621, 666, 669, 675, 677, 679, 678, 680, 681, 682, 684, 686, 687, 685, 686, 690]
```

2026-11-07 621 → 2026-12-07 690（+69）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `2ee2ae71ccb3` · [字段定义](../../DATASET.md)*
