# cnblogs/dashscope-sdk

⭐ 119 · C# · MIT · 推送 2026-12-07 · [GitHub](https://github.com/cnblogs/dashscope-sdk) · [官网](https://www.nuget.org/packages/Cnblogs.DashScope.AspNetCore) · 组织维护 · 中文 README

**给 .NET 开发者的非官方 DashScope（百炼）服务 SDK**

由博客园团队维护的非官方 DashScope（百炼）.NET SDK，提供三个 NuGet 包：通用客户端、ASP.NET Core 集成包与 Microsoft.Extensions.AI 适配包。支持文本补全、嵌入、对话、TTS、语音识别、实时会话与图像生成客户端；按模型白名单自动选择多模态/文本端点，支持 AutoSyncModelList 从服务端模型列表查询，提供 OpenTelemetry 遥测、工具调用、联网搜索与代码解释器的映射。默认北京区域，可指定新加坡等其他区域。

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

- 三个 NuGet 包：通用 SDK、ASP.NET Core DI 集成、Microsoft.Extensions.AI 适配
- 支持对话、嵌入、TTS、语音转文字、实时会话、图像生成等客户端类型
- 内置多模态/文本端点白名单，支持 AutoSyncModelList 服务端模型列表查询
- OpenTelemetry 遥测、函数调用、HostedWebSearchTool 与 HostedCodeInterpreterTool 映射

## 适用场景

- 在 .NET 应用中通过依赖注入接入 DashScope 服务
- 用 Microsoft.Extensions.AI 的 IChatClient 抽象调用通义千问等模型
- 在 ASP.NET Core 中配置 API key 与区域后直接调用文本补全与嵌入
- 为模型管线接入 OpenTelemetry 遥测与联网搜索/代码解释器工具

## 场景标签

 · 领域:LLM 基础设施/SDK

## 证据(README 行号)

> L7: A non-official DashScope (Bailian) service SDK maintained by Cnblogs.
> L57: var client = new DashScopeClient("your-api-key", region: DashScopeRegion.Singapore).AsChatClient("qwen4-max");

## 星数曲线

```mermaid
xychart-beta
    title "cnblogs/dashscope-sdk 星数(近 2 点)"
    x-axis ["2026-11-10", "2026-12-09"]
    y-axis "stars" 118 --> 120
    line [119, 119]
```

2026-11-10 119 → 2026-12-09 119（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `39502a39aafa` · [字段定义](../../DATASET.md)*
