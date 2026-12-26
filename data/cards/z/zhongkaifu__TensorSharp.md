# zhongkaifu/TensorSharp

⭐ 735 · C# · BSD-3-Clause · 推送 2026-12-25 · [GitHub](https://github.com/zhongkaifu/TensorSharp) · [官网](https://tensorsharp.ai) · 个人维护

**.NET 本地 GGUF 模型推理引擎与 Agent 运行时**

面向 .NET 开发者与本地模型用户的推理引擎，读取 GGUF 与部分 Safetensors 权重，提供 CLI、浏览器聊天、兼容 Ollama/OpenAI/Anthropic 的 HTTP API 及可嵌入 .NET 应用的库形态；覆盖文本、多模态输入、嵌入、图像/视频生成、知识集合与带代码工具的 Agent Skills。CPU 用托管 C# 内核，GPU 支持 CUDA/Metal/Vulkan 后端（按模型而异）；另以 TensorAgent 应用发布 iPhone/iPad/Mac/Windows 桌面端。服务器无内置认证与 TLS，需自行置于防火墙或反向代理之后。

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
- 托管 C# CPU 内核与原生 CUDA/Metal/Vulkan 加速后端
- 默认开启 continuous batching 与 paged Radix 前缀共享 KV cache，支持投机解码与多 GPU
- AgentHost 提供 17 个内置技能与文件/shell/文档工作流

## 适用场景

- 在 Windows/macOS/Linux 本地运行 GGUF 模型并通过 API 接入自有程序
- 搭建带个人知识集合与引用摘录的本地聊天服务
- 用 Agent Skills 执行文件、shell 与文档处理工作流
- 在 iPhone/iPad/Mac/Windows 桌面端使用本地聊天应用

## 场景标签

`推理引擎` `聊天机器人` `多模态` `视频生成` · 领域:对话与助手

## 证据(README 行号)

> L10: **TensorSharp is a .NET 11 inference engine for local GGUF models and supported Safetensors checkpoints.** Run it o
> L27: - **Agent Skills and code tools.** `TensorSharp.AgentHost` adds file, shell and document workflows. The 17 bundled 

## 星数曲线

```mermaid
xychart-beta
    title "zhongkaifu/TensorSharp 星数(近 18 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 677 --> 740
    line [682, 684, 686, 687, 685, 686, 690, 693, 707, 714, 715, 717, 718, 719, 722, 724, 732, 735]
```

2026-11-27 682 → 2026-12-26 735（+53）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `9454685f67b5` · [字段定义](../../DATASET.md)*
