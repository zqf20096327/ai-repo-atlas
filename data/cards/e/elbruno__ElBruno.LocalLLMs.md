# elbruno/ElBruno.LocalLLMs

⭐ 26 · C# · MIT · 推送 2026-11-18 · [GitHub](https://github.com/elbruno/ElBruno.LocalLLMs) · 个人维护

**.NET 开发者在本地通过 IChatClient 运行 ONNX LLM 的 C# 库**

C# 类库，通过实现 Microsoft.Extensions.AI 的 IChatClient 接口在本地运行 LLM，底层基于 ONNX Runtime GenAI 与 bitnet.cpp。首次使用时自动从 HuggingFace 下载模型（默认 Phi-3.5 mini）并缓存；支持 token 流式输出、DI 注册（AddLocalLLMs）、OpenTelemetry 诊断、CPU/CUDA/DirectML 执行提供者与自动回退。配套 RAG 管线、Blazor 组件、决策模型等扩展包，通过 NuGet 分发，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- IChatClient 实现，与 Microsoft.Extensions.AI 集成
- 模型自动从 HuggingFace 下载并本地缓存
- CPU/CUDA/DirectML 多硬件执行提供者与自动回退
- 扩展包覆盖 RAG、Blazor 组件、决策模型、BitNet

## 适用场景

- 在 ASP.NET Core 应用中通过 DI 接入本地 LLM 推理
- 无网络依赖环境下做本地对话补全与嵌入
- 用 Blazor 组件快速搭建本地模型演示界面
- 对每个请求返回类型化判定结果的场景调用决策模型

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L12: ## Run local LLMs in .NET through IChatClient 🧠
> L22: - 🔌 **`IChatClient` implementation** — seamless integration with Microsoft.Extensions.AI
> L39: |`ElBruno.LocalLLMs`|NuGet|Downloads|Core library — ONNX Runtime GenAI models via IChatClient|

## 星数曲线

```mermaid
xychart-beta
    title "elbruno/ElBruno.LocalLLMs 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-11-24 26 → 2026-12-23 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `8da8d5d03e01` · [字段定义](../../DATASET.md)*
