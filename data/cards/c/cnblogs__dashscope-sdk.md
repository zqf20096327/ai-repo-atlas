# cnblogs/dashscope-sdk

⭐ 119 · C# · MIT · 推送 2026-12-19 · [GitHub](https://github.com/cnblogs/dashscope-sdk) · [官网](https://www.nuget.org/packages/Cnblogs.DashScope.AspNetCore) · 组织维护 · 中文 README

**给 .NET 开发者的非官方 DashScope（百炼）服务 SDK**

由博客园（Cnblogs）维护的 .NET SDK，封装 DashScope（百炼）服务的 HTTP 与 WebSocket 接口，提供三个 NuGet 包：通用客户端、ASP.NET Core 依赖注入集成，以及对接 Microsoft.Extensions.AI 抽象的适配包。支持文本/多模态对话、嵌入、TTS、实时语音识别、Omni 实时会话、图像生成、托管文件上传与服务端工具（联网搜索、代码解释器）。默认北京区域，其他区域需显式传入 region 参数。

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

- 三个 NuGet 包：通用 SDK、ASP.NET Core 集成、Microsoft.Extensions.AI 适配
- 支持对话、嵌入、TTS、语音识别、实时多模态会话与图像生成 API
- 文本/多模态端点按模型自动路由，可配置 AutoSyncModelList 同步模型列表
- 支持 OpenTelemetry 遥测及 RawRepresentation 传递未封装参数

## 适用场景

- 在 .NET 应用中接入通义千问等百炼模型生成对话与嵌入
- 在 ASP.NET Core 中通过依赖注入调用 DashScope 客户端
- 为应用添加语音合成、实时语音识别与文生图能力
- 使用 IChatClient 抽象统一管理服务端搜索与代码解释器工具

## 场景标签

 · 领域:LLM 基础设施/SDK

## 证据(README 行号)

> L7: A non-official DashScope (Bailian) service SDK maintained by Cnblogs.
> L52: ### Using `Microsoft.Extensions.AI`
> L29: builder.AddDashScopeClient(builder.Configuration);

## 星数曲线

```mermaid
xychart-beta
    title "cnblogs/dashscope-sdk 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 118 --> 120
    line [119, 119]
```

2026-11-20 119 → 2026-12-19 119（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `5390ad87d93e` · [字段定义](../../DATASET.md)*
