# rabuckley/GeminiDotnet

⭐ 38 · C# · MIT · 推送 2026-11-24 · [GitHub](https://github.com/rabuckley/GeminiDotnet) · 个人维护

**给 .NET 开发者的 Google Gemini API 客户端库**

GeminiDotnet 是一个 C#/.NET 库，用于调用 Google 的 Gemini API，通过 System.Text.Json 源生成支持 Native AOT。提供两个 NuGet 包：GeminiDotnet 直接访问 Gemini API，GeminiDotnet.Extensions.AI 通过 Microsoft.Extensions.AI 的通用接口实现模型提供商可替换。示例覆盖流式文本生成、函数自动执行、代码解释器、远程 MCP 服务器接入等。README 未给出完整安装命令；V1Beta 部分声明可在任意版本破坏性变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 两个 NuGet 包：直接访问 Gemini API 与 Microsoft.Extensions.AI 适配
- 通过 System.Text.Json 源生成支持 Native AOT
- 示例覆盖流式生成、函数执行、代码解释器与远程 MCP 服务器
- 发送前校验工具配置并抛出 GeminiMappingException，避免计费的空工具调用响应

## 适用场景

- 在 .NET 应用中接入 Gemini 的流式文本生成
- 通过 Microsoft.Extensions.AI 接口在多个模型提供商间切换
- 让 Gemini 调用 .NET 本地函数或服务端代码解释器
- 为 Gemini 接入远程 MCP 服务器工具

## 场景标签

 · 领域:LLM 基础设施/客户端库

## 证据(README 行号)

> L3: GeminiDotnet is a .NET client for Google's Gemini API. It supports Native AOT through System.Text.Json source genera
> L5: - Use `GeminiDotnet.Extensions.AI` with `Microsoft.Extensions.AI` if you want to swap model providers through a comm

## 星数曲线

```mermaid
xychart-beta
    title "rabuckley/GeminiDotnet 星数(近 3 点)"
    x-axis ["2026-11-08", "2026-11-13", "2026-12-08"]
    y-axis "stars" 37 --> 40
    line [39, 38, 38]
```

2026-11-08 39 → 2026-12-08 38（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `0c922ac8cead` · [字段定义](../../DATASET.md)*
