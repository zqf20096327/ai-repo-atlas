# cnblogs/dashscope-sdk

⭐ 119 · C# · MIT · 推送 2026-12-04 · [GitHub](https://github.com/cnblogs/dashscope-sdk) · [官网](https://www.nuget.org/packages/Cnblogs.DashScope.AspNetCore) · 组织维护 · 中文 README

**为 .NET 开发者提供的非官方 DashScope 服务 SDK**

由博客园团队维护的非官方 DashScope（百炼）.NET SDK，以 NuGet 包分发三个组件：通用客户端、ASP.NET Core 集成包，以及实现 Microsoft.Extensions.AI 接口的适配包。支持文本补全、聊天、嵌入、语音合成、语音识别、实时会话、图像生成与托管文件上传下载；按模型白名单自动选择多模态或文本端点，并提供 OpenTelemetry 遥测、工具调用与联网搜索引用。README 提示项目处于开发中，小版本也可能出现破坏性变更。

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

- 提供 DashScopeClient、ASP.NET Core 依赖注入与 Microsoft.Extensions.AI 三种接入方式
- 覆盖聊天、嵌入、TTS、语音识别、实时会话、图像生成与托管文件 API
- 按模型白名单或服务端模型列表自动映射多模态/文本端点
- 支持 OpenTelemetry 遥测、函数调用与联网搜索引用标注

## 适用场景

- 在 .NET 应用中接入 DashScope/百炼的通义系列模型
- 在 ASP.NET Core 中通过依赖注入统一管理 DashScope 客户端
- 为聊天、语音、图像等能力接入 OpenTelemetry 可观测性管道

## 场景标签

`图像生成` `语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L7: A non-official DashScope (Bailian) service SDK maintained by Cnblogs.
> L15: Install NuGet package `Cnblogs.DashScope.Sdk`
> L52: ### Using `Microsoft.Extensions.AI` Interface

## 星数曲线

```mermaid
xychart-beta
    title "cnblogs/dashscope-sdk 星数(近 2 点)"
    x-axis ["2026-11-06", "2026-12-06"]
    y-axis "stars" 118 --> 120
    line [119, 119]
```

2026-11-06 119 → 2026-12-06 119（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `fabb85299421` · [字段定义](../../DATASET.md)*
