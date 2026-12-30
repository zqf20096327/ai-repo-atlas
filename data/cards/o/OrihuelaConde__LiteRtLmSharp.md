# OrihuelaConde/LiteRtLmSharp

⭐ 15 · C# · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/OrihuelaConde/LiteRtLmSharp) · [官网](https://orihuelaconde.github.io/LiteRtLmSharp/) · 个人维护

**.NET 开发者的端侧 LLM 推理绑定：在本地运行 Gemma**

Google LiteRT-LM 的非官方 .NET 绑定，通过 P/Invoke 封装其 C API，把端侧 LLM 推理（如 Gemma）带到 Windows/Linux/Android/macOS/MAUI，原生二进制按 RID 以 NuGet 包分发。功能覆盖流式对话、函数调用、推理模式、多模态附件、会话状态持久化、token 计数、投机解码与引擎调优，并提供 Microsoft.Extensions.AI 与 Semantic Kernel 连接器。限制：仅支持 .NET 10，默认同时只允许一个聊天引擎，取消的发送会消耗其会话。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 P/Invoke 封装 LiteRT-LM C API，原生库按 RID 以 NuGet 分发
- 支持流式对话、函数调用、Gemma thinking 推理模式与图像/音频多模态
- 提供 IChatClient/IEmbeddingGenerator 与 Semantic Kernel 连接器包
- Native AOT 兼容，源生成 P/Invoke 无运行时封送

## 适用场景

- 在 MAUI 应用中离线运行 Gemma 流式对话
- 为 .NET 应用添加端侧 RAG 文本嵌入
- 通过 Semantic Kernel 注册本地模型并调用插件

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L19: .NET 10 bindings for Google's LiteRT-LM — on-device
> L20: LLM inference (e.g. Gemma) via P/Invoke over its C API, with native binaries distributed per-RID as
> L109: |**.NET AI ecosystem**|`IChatClient`, `IEmbeddingGenerator` + Semantic Kernel connectors (below)|

## 星数曲线

```mermaid
xychart-beta
    title "OrihuelaConde/LiteRtLmSharp 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-12", "2026-12-30"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-12-01 14 → 2026-12-30 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `4f43c8ca18e5` · [字段定义](../../DATASET.md)*
