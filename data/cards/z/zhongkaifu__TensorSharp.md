# zhongkaifu/TensorSharp

⭐ 724 · C# · BSD-3-Clause · 推送 2026-12-23 · [GitHub](https://github.com/zhongkaifu/TensorSharp) · [官网](https://tensorsharp.ai) · 个人维护 · 中文 README

**.NET 本地 GGUF 推理引擎与 agent 运行时，多端可用**

面向 .NET 开发者与本地模型用户的推理引擎：加载 GGUF 及部分 Safetensors 模型，覆盖文本、多模态、嵌入、图像/视频/音频生成等模态；通过 CLI、浏览器聊天、Ollama/OpenAI/Anthropic 兼容 HTTP API 暴露模型输出，并可嵌入 .NET 应用。运行时支持 C# CPU 内核与 CUDA/Metal/Vulkan 后端，含连续批处理、前缀共享 KV 缓存、推测解码；附带 TensorHost agent 运行时（17 个内置技能、代码工具、子代理委派）与知识集合检索。服务器无内置认证或 TLS，需自置于防火墙/反向代理之后。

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

- CLI、浏览器聊天与 Ollama/OpenAI/Anthropic 兼容 API 多接口访问同一引擎
- C# CPU 内核与 CUDA/Metal/Vulkan 原生后端，支持多 GPU
- 连续批处理、分页 Radix 前缀共享 KV 缓存、推测解码
- AgentHost 提供 17 个内置技能、文件/shell/文档工具与子代理委派

## 适用场景

- 在 Windows/macOS/Linux 本地运行 GGUF 大模型对话
- 用兼容 API 把本地模型接入现有应用
- 在 iPhone/iPad/Mac/Windows 桌面端使用本地聊天与技能
- 构建带代码工具与知识集合检索的 agent 工作流

## 场景标签

`推理引擎` `多模态` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: **TensorSharp is a .NET 11 inference engine for local GGUF models and supported Safetensors checkpoints.** Run it on
> L24: - **Agent Skills and code tools.** `TensorSharp.AgentHost` adds file, shell and document workflows. The 17 bundled 

## 星数曲线

```mermaid
xychart-beta
    title "zhongkaifu/TensorSharp 星数(近 16 点)"
    x-axis ["2026-11-25", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-23", "2026-12-24"]
    y-axis "stars" 678 --> 728
    line [682, 684, 686, 687, 685, 686, 690, 693, 707, 714, 715, 717, 718, 719, 722, 724]
```

2026-11-25 682 → 2026-12-24 724（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `f3f4aa21bd01` · [字段定义](../../DATASET.md)*
