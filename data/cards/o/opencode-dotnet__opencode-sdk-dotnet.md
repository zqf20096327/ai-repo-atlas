# opencode-dotnet/opencode-sdk-dotnet

⭐ 48 · C# · MIT · 推送 2026-12-24 · [GitHub](https://github.com/opencode-dotnet/opencode-sdk-dotnet) · [官网](https://www.nuget.org/packages/OpenCodeDotNet.Sdk/) · 个人维护

**.NET 开发者接入 opencode HTTP API 的类型化客户端 SDK**

面向 C#/.NET 开发者的非官方类型化 SDK，封装 opencode 服务器（2.x 版本）的 HTTP API。可启动私有服务器进程或连接已有服务器、向会话发送 prompt 并流式读取回复、应答 agent 的权限请求、查看每轮变更。API 按领域拆分为多个可独立注入的子客户端；提供依赖注入扩展包与四个可运行示例（控制台、Blazor 仪表盘、托管服务、Native AOT）。支持 netstandard2.0/net472/net10.0/net11.0，仅支持 NuGet 最新版本；实时事件流无重放，订阅队列上限 4,096 条。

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

- 覆盖 pin 版本下全部 opencode HTTP API，含无 discriminator 的联合类型
- 四种连接模式：私有进程、已有服务器、CLI 共享后台服务、CLI 同款解析
- System.Text.Json source generation、无反射，两个包声明 IsAotCompatible
- 默认抛类型化异常，NoThrow 选项将声明性 API 错误返回在响应中

## 适用场景

- 从 C# 程序驱动 opencode coding agent 并流式读取回复
- 搭建本地仪表盘监控会话并处理权限请求
- 在 CI 步骤中以退出码方式调用一次 agent prompt

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: A typed .NET client for the opencode server: the HTTP API
> L98: experimental browser tunnel has no door. `OpenCodeClient` exposes one sub-client per area of the API,

## 星数曲线

```mermaid
xychart-beta
    title "opencode-dotnet/opencode-sdk-dotnet 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-12", "2026-12-22", "2026-12-24"]
    y-axis "stars" 45 --> 49
    line [46, 47, 48, 48]
```

2026-11-25 46 → 2026-12-24 48（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `d205b111be32` · [字段定义](../../DATASET.md)*
