# tryAGI/Anthropic

⭐ 44 · C# · MIT · 推送 2026-12-03 · [GitHub](https://github.com/tryAGI/Anthropic) · [官网](https://tryagi.github.io/Anthropic/) · 组织维护

**面向 .NET 开发者的 Anthropic Claude API C# SDK**

由 AutoSDK 从官方 OpenAPI 规范生成的第三方 C# SDK（非 Anthropic 官方，README 附免责声明），通过 NuGet 分发，MIT 许可。覆盖 Anthropic API 全部端点，含批量请求、token 计数与 prompt caching；提供源生成器以 C# 接口原生定义工具（tool calling），支持流式输出、视觉输入，并实现 Microsoft.Extensions.AI 的 IChatClient 以接入 .NET AI 生态。随 OpenAPI 规范更新自动发布 preview 版本，支持 .NET Framework/.NET Standard 2.0 与 NativeAOT。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于官方 OpenAPI 规范由 AutoSDK 自动生成并自动发布更新
- 源生成器支持以 C# 接口原生定义工具（tool calling）
- 实现 IChatClient，接入 Microsoft.Extensions.AI
- 支持全部 API 端点：批量请求、count tokens、prompt caching

## 适用场景

- 在 .NET/C# 项目中调用 Claude 对话补全与流式输出
- 通过 C# 接口定义工具并实现 function calling
- 在 Microsoft.Extensions.AI 生态中作为 IChatClient 后端使用

## 场景标签

 · 领域:LLM 基础设施/SDK

## 证据(README 行号)

> L11: - Fully generated C# SDK based on official OpenAPI specification using AutoSDK
> L17: - Supports all endpoints of the API, including batch requests, count tokens, and prompt caching.
> L43: The SDK implements `IChatClient` for seamless integration with the .NET AI ecosystem:

## 星数曲线

```mermaid
xychart-beta
    title "tryAGI/Anthropic 星数(近 3 点)"
    x-axis ["2026-11-01", "2026-11-13", "2026-12-04"]
    y-axis "stars" 42 --> 45
    line [43, 44, 44]
```

2026-11-01 43 → 2026-12-04 44（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `d6af32229373` · [字段定义](../../DATASET.md)*
