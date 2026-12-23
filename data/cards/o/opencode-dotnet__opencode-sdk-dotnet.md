# opencode-dotnet/opencode-sdk-dotnet

⭐ 48 · C# · MIT · 推送 2026-12-22 · [GitHub](https://github.com/opencode-dotnet/opencode-sdk-dotnet) · [官网](https://www.nuget.org/packages/OpenCodeDotNet.Sdk/) · 个人维护

**.NET 开发者访问 opencode 服务器的类型化 HTTP SDK**

非官方的 opencode HTTP API 类型化 .NET 客户端，封协议版本为 OpenCode 2.x。功能包括启动或连接 opencode 服务器、向会话发送 prompt、流式读取回复、响应 agent 权限请求、查看回合的文件变更。覆盖全部 HTTP API 与 5 条 WebSocket 中的 3 条，提供依赖注入扩展包、类型化请求/响应与异常、System.Text.Json 源生成（无反射，声明 AOT 兼容）。限制：事件流无重放、实验性 API 需显式 opt-in、仅支持 NuGet 最新版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 pin 版本的完整 opencode HTTP API 及 3 条 WebSocket 连接
- 四种连接模式：私有服务器/已有服务器/后台服务/CLI 共享服务
- 类型化响应与异常，JSON 走 System.Text.Json 源生成，net10.0/net11.0 声明 AOT 兼容
- playground 含 QuickStart、Blazor 仪表盘、Generic Host Worker、Native AOT CLI 四个示例应用

## 适用场景

- 在 C# 程序中向 opencode 会话发送 prompt 并流式读取回复
- 构建本地仪表盘监控会话并响应 agent 的权限请求
- 把 prompt 调用接入 CI 步骤或托管服务

## 场景标签

 · 领域:开发工具/SDK

## 证据(README 行号)

> L7: A typed .NET client for the opencode server: the HTTP API
> L10: agent's permission requests, and see what a turn changed. The SDK speaks the OpenCode 2.x API.
> L95: The SDK covers the whole opencode HTTP API at the pinned version, and three of its five WebSocket

## 星数曲线

```mermaid
xychart-beta
    title "opencode-dotnet/opencode-sdk-dotnet 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-12-12", "2026-12-22", "2026-12-23"]
    y-axis "stars" 45 --> 49
    line [46, 47, 48, 48]
```

2026-11-24 46 → 2026-12-23 48（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `097a28dc171d` · [字段定义](../../DATASET.md)*
