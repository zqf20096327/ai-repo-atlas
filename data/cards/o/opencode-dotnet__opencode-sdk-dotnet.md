# opencode-dotnet/opencode-sdk-dotnet

⭐ 48 · C# · MIT · 推送 2026-12-22 · [GitHub](https://github.com/opencode-dotnet/opencode-sdk-dotnet) · [官网](https://www.nuget.org/packages/OpenCodeDotNet.Sdk/) · 个人维护

**.NET 开发者接入 opencode HTTP API 的类型化 SDK**

非官方的类型化 .NET 客户端，面向 opencode 服务器的 HTTP API（OpenCode 2.x）——即 TUI、桌面、Web UI 等前端共用的接口。支持启动私有服务器进程或连接已有服务器，向会话发送提示、流式读取模型回复、回应 agent 的权限请求，并查看一轮变更。通过 NuGet 分发两个包（核心 SDK 与依赖注入扩展包），含四个可运行示例程序；覆盖除一个已弃用操作和三条 WebSocket 连接外的全部 API。版本号跟随上游 opencode 的 pin 发布节奏，MIT 许可。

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

- 类型化请求/响应与类型化异常，默认抛错或 NoThrow 返回声明性 API 错误
- 四种连接模式：私有服务器、已有服务器、CLI 共享的后台服务、CLI 所选服务器
- System.Text.Json 源生成、无反射，声明 IsAotCompatible
- 四个可运行示例：QuickStart、HQ 仪表盘、Worker 守护服务、Native AOT CLI

## 适用场景

- 在 C# 程序中向 opencode 会话发送提示并流式读取回复
- 为 opencode 构建本地仪表盘以监控会话和处理权限请求
- 把 opencode 调用嵌入 CI 步骤（按退出码判定）

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: A typed .NET client for the opencode server: the HTTP API
> L8: that every opencode front-end (TUI, desktop, web UI, plugins) uses. From C#, you start a server or
> L10: agent's permission requests, and see what a turn changed. The SDK speaks the OpenCode 2.x API.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `91e7d5b6321d` · [字段定义](../../DATASET.md)*
