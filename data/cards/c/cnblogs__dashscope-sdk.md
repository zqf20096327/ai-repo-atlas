# cnblogs/dashscope-sdk

⭐ 119 · C# · MIT · 推送 2026-12-19 · [GitHub](https://github.com/cnblogs/dashscope-sdk) · [官网](https://www.nuget.org/packages/Cnblogs.DashScope.AspNetCore) · 组织维护 · 中文 README

**.NET 开发者接入阿里云百炼 DashScope 服务的 SDK**

由 Cnblogs 维护的非官方 DashScope（百炼）服务 SDK，以 NuGet 包形式提供（通用版、ASP.NET Core 版、Microsoft.Extensions.AI 适配版）。支持文本补全、对话、嵌入、TTS、语音识别、实时多模态会话、图像生成与托管文件上传，封装了文本/多模态端点自动路由、批量拆分、工具调用、服务端联网搜索与代码解释器，并提供 OpenTelemetry 遥测与原始参数回退通道。面向在 .NET 应用中调用百炼模型服务的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 IChatClient/IEmbeddingGenerator/ITextToSpeechClient/ISpeechToTextClient/IRealtimeClient/IImageGenerator 等标准接口封装
- 按模型自动路由文本/多模态端点，支持 AutoSyncModelList 同步模型列表
- 支持服务端 web search、代码解释器与 function calling，并附 OpenTelemetry 遥测
- 通过 RawRepresentation 传递 M.E.AI 未覆盖的原始参数

## 适用场景

- 在 ASP.NET Core 应用中依赖注入方式调用通义系列模型
- 为 .NET 应用添加嵌入检索、语音识别或语音合成能力
- 通过实时 WebSocket 会话构建语音/图像多模态对话

## 场景标签

 · 领域:AI 基础设施/服务 SDK

## 证据(README 行号)

> L7: A non-official DashScope (Bailian) service SDK maintained by Cnblogs.
> L15: Install NuGet package `Cnblogs.DashScope.Sdk`
> L57: var chatClient = client.AsChatClient("qwen3.7-plus");

## 星数曲线

```mermaid
xychart-beta
    title "cnblogs/dashscope-sdk 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 118 --> 120
    line [119, 119]
```

2026-11-22 119 → 2026-12-21 119（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `c93d6a394942` · [字段定义](../../DATASET.md)*
