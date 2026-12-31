# opencode-dotnet/opencode-sdk-dotnet

⭐ 47 · C# · MIT · 推送 2026-12-28 · [GitHub](https://github.com/opencode-dotnet/opencode-sdk-dotnet) · [官网](https://www.nuget.org/packages/OpenCodeDotNet.Sdk/) · 个人维护

**面向 .NET 开发者的 opencode HTTP API 非官方类型化 SDK**

针对 OpenCode 服务器 2.x HTTP API 的非官方 .NET 类型化客户端，与 OpenCode 官方终端/桌面/Web 程序使用同一 API。支持启动私有服务器或连接已有服务器、发送提示、流式读取模型回答、应答权限请求、查看变更文件；提供 WebSocket 连接、类型化异常、分页枚举与 Native AOT 支持，自带依赖注入扩展包。要求 .NET 10/11 或 .NET Framework 4.7.2+，.NET 8/9 不受支持。明确声明独立于 OpenCode 团队，未被其维护或认可。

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

- 覆盖 OpenCode HTTP API 全部接口，含无判别符联合类型的类型化表示
- 支持私有服务器、已有服务器、CLI 共享后台服务等多种连接模式
- WebSocket：终端、持久终端与客户端托管 MCP 连接
- 依赖注入扩展包与 Native AOT/trimming 支持

## 适用场景

- 在 .NET 应用中集成 opencode 编码代理会话
- 用 Blazor/Worker 等托管应用监控代理会话与权限请求
- 以 CI 步骤脚本化运行 opencode 会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Build .NET applications that use OpenCode to read, write and review code.
> L9: the HTTP API of the OpenCode server, version 2.x: the same API
> L12: > **Unofficial.** This project is independent of the OpenCode team, which neither

## 星数曲线

```mermaid
xychart-beta
    title "opencode-dotnet/opencode-sdk-dotnet 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-12", "2026-12-22", "2026-12-30", "2026-12-31"]
    y-axis "stars" 45 --> 49
    line [46, 47, 48, 47, 47]
```

2026-12-02 46 → 2026-12-31 47（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `15d7711eb388` · [字段定义](../../DATASET.md)*
