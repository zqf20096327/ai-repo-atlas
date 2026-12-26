# opencode-dotnet/opencode-sdk-dotnet

⭐ 48 · C# · MIT · 推送 2026-12-25 · [GitHub](https://github.com/opencode-dotnet/opencode-sdk-dotnet) · [官网](https://www.nuget.org/packages/OpenCodeDotNet.Sdk/) · 个人维护

**面向 .NET 开发者的 OpenCode HTTP API 非官方类型化 SDK**

为 OpenCode 编码代理服务器 v2.x HTTP API 提供类型化 .NET 客户端：可启动本地服务器或连接已有服务器，发送 prompt、流式读取模型回答、响应权限请求、查看变更文件。覆盖除一个弃用操作外的全部 API，支持 5 个 WebSocket 连接中的 4 个，全链路类型化并支持 Native AOT/trimming。非官方项目，与 OpenCode 团队无关。支持 .NET 10/11 与 .NET Framework 4.7.2+，补丁版本可能破坏生成类型。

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

- 覆盖 OpenCode v2.x HTTP API 的类型化客户端，支持流式回答与权限请求交互
- 4 个 WebSocket 连接：终端、持久终端、客户端 MCP、浏览器隧道
- .NET 10/11 上支持 Native AOT 与 trimming，JSON 源生成无反射
- 提供 DI 扩展包 OpenCodeDotNet.Sdk.Extensions

## 适用场景

- 在 .NET 应用中集成 OpenCode 编码代理并流式读取回答
- 用 Worker 服务跟随代理事件并在服务结束时退出以便重启
- 在 CI 步骤中以退出码适配 OpenCode 调用

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: model writes it, answer permission requests and see which files changed. The SDK is a typed client for
> L9: the HTTP API of the OpenCode server, version 2.x.
> L5: Build .NET applications that use OpenCode to read, write and review code.

## 星数曲线

```mermaid
xychart-beta
    title "opencode-dotnet/opencode-sdk-dotnet 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-12", "2026-12-22", "2026-12-26"]
    y-axis "stars" 45 --> 49
    line [46, 47, 48, 48]
```

2026-11-27 46 → 2026-12-26 48（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `2baad9141795` · [字段定义](../../DATASET.md)*
