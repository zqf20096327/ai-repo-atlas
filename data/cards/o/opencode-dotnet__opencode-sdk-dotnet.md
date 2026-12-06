# opencode-dotnet/opencode-sdk-dotnet

⭐ 46 · C# · MIT · 推送 2026-12-03 · [GitHub](https://github.com/opencode-dotnet/opencode-sdk-dotnet) · [官网](https://www.nuget.org/packages/OpenCodeDotNet.Sdk/) · 个人维护

**面向 .NET 开发者的 opencode HTTP API 类型化客户端 SDK**

非官方的 .NET 类型化 SDK，对接 opencode 服务器（各 opencode 前端共用的 HTTP API）。开发者可从 C# 启动或连接服务器、向会话发送提示、流式读取模型回复、应答 agent 权限请求并查看一轮改动。覆盖固定版本的全部 HTTP API 及 3/5 个 WebSocket 连接，支持依赖注入扩展包，四个 playground 示例应用展示用途。不支持 .NET 8 运行时（未测试），事件流断线无重放。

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

- 类型化请求/响应与 typed exception（支持 NoThrow 选项）
- 四种连接模式：私有服务器/已有服务器/后台服务/CLI 共享
- JSON 使用 System.Text.Json 源生成，无反射，声明 IsAotCompatible
- 附带四个可运行示例：QuickStart/HQ/Worker/AotCli

## 适用场景

- 在 C# 程序中以编程方式驱动 opencode 会话与流式回复
- 构建监控 opencode 会话并应答权限请求的本地面板
- 将 opencode 步骤接入 CI 或后台托管服务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: A typed .NET client for the opencode server: the HTTP API
> L10: agent's permission requests, and see what a turn changed. The SDK speaks the OpenCode 2.x API.
> L15: dotnet add package OpenCodeDotNet.Sdk

## 星数曲线

```mermaid
xychart-beta
    title "opencode-dotnet/opencode-sdk-dotnet 星数(近 4 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-12-06"]
    y-axis "stars" 40 --> 47
    line [41, 45, 46, 46]
```

2026-11-08 41 → 2026-12-06 46（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `6447142bef91` · [字段定义](../../DATASET.md)*
