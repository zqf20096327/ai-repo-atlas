# cnblogs/dashscope-sdk

⭐ 119 · C# · MIT · 推送 2026-12-06 · [GitHub](https://github.com/cnblogs/dashscope-sdk) · [官网](https://www.nuget.org/packages/Cnblogs.DashScope.AspNetCore) · 组织维护 · 中文 README

**博客园维护的非官方 .NET DashScope（百炼）服务 SDK**

面向 .NET 开发者封装阿里云 DashScope（百炼）服务访问：提供 DashScopeClient 客户端、ASP.NET Core 依赖注入集成包，并实现 Microsoft.Extensions.AI 的 IChatClient 等接口，覆盖文本生成、多模态、嵌入、TTS、语音识别、实时会话、图像生成、工具调用、联网搜索与托管文件上传下载。SDK 内置多模态/文本端点白名单，可按模型自动选择端点，亦支持 AutoSyncModelList 按服务端模型列表动态判定；遥测可接入 OpenTelemetry。属于服务接入 SDK，模型输出由远端服务产生。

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

- 提供 NuGet 三个包：通用 SDK、ASP.NET Core 集成、Microsoft.Extensions.AI 适配
- 支持文本/多模态对话、嵌入、TTS、语音转写、实时会话与图像生成客户端
- 内置端点白名单并支持 AutoSyncModelList 按服务端模型列表自动选择 API
- 遥测与 OpenTelemetry gen_ai 语义约定集成，含 ToolCall 与联网搜索引用标注

## 适用场景

- 在 .NET 应用中接入 DashScope/百炼服务调用 qwen 系列模型
- 通过 Microsoft.Extensions.AI 的 IChatClient 抽象统一调用对话与嵌入能力
- 为 ASP.NET Core 应用以依赖注入方式配置 DashScope 客户端
- 需要对话引用来源或上传文件供 qwen-long 等模型阅读的场景

## 场景标签

 · 领域:LLM 基础设施/服务 SDK

## 证据(README 行号)

> L7: A non-official DashScope (Bailian) service SDK maintained by Cnblogs.
> L15: Install NuGet package `Cnblogs.DashScope.Sdk`
> L57: var client = new DashScopeClient("your-api-key", region: DashScopeRegion.Singapore).AsChatClient("qwen4-max");

## 星数曲线

```mermaid
xychart-beta
    title "cnblogs/dashscope-sdk 星数(近 2 点)"
    x-axis ["2026-11-08", "2026-12-08"]
    y-axis "stars" 118 --> 120
    line [119, 119]
```

2026-11-08 119 → 2026-12-08 119（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `093384a6ab54` · [字段定义](../../DATASET.md)*
