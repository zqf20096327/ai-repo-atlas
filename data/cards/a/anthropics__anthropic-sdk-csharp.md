# anthropics/anthropic-sdk-csharp

⭐ 352 · C# · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/anthropics/anthropic-sdk-csharp) · 组织维护

**C# 开发者接入 Claude API 的官方 SDK**

Anthropic 官方 C# SDK，供 .NET 应用调用 Claude API。通过 NuGet 包 Anthropic 分发，v10+ 起取代此前 tryAGI 社区版（旧包已迁移为 tryAGI.Anthropic，旧客户端需改引用以继续使用）。提供 Messages 等模型的类型化访问，文档在 platform.claude.com。要求 .NET Standard 2.0+，采用 Apache 2.0 许可，早期版本及此前的第三方贡献保留 MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 官方 SDK，v10+ 起为 Anthropic 官方 C# 包
- NuGet 分发，dotnet add package 一条命令安装
- 提供 Messages API 的类型化 C# 访问
- 要求 .NET Standard 2.0+，兼容较广的 .NET 运行时

## 适用场景

- 在 C#/.NET 应用中调用 Claude API 生成文本
- 将旧版 tryAGI 社区 SDK 迁移到官方包
- 为 .NET 服务端程序接入 Anthropic 模型能力

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8: The Anthropic SDK for C# provides access to the Claude API from C# applications.
> L6: > As of version 10+, the `Anthropic` package is now the official Anthropic SDK for C#. Package versions 3.X and belo

## 星数曲线

```mermaid
xychart-beta
    title "anthropics/anthropic-sdk-csharp 星数(近 10 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-15", "2026-12-19", "2026-12-20"]
    y-axis "stars" 346 --> 353
    line [347, 348, 347, 348, 349, 351, 352, 351, 352, 352]
```

2026-11-21 347 → 2026-12-20 352（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `4160a6b45a4d` · [字段定义](../../DATASET.md)*
