# opencode-dotnet/opencode-sdk-dotnet

⭐ 48 · C# · MIT · 推送 2026-12-24 · [GitHub](https://github.com/opencode-dotnet/opencode-sdk-dotnet) · [官网](https://www.nuget.org/packages/OpenCodeDotNet.Sdk/) · 个人维护

**面向 .NET 开发者的 opencode HTTP API 非官方类型化 SDK**

非官方的 .NET 客户端库，封装 opencode 服务器 HTTP API：可启动私有服务器或连接已有服务器、发送提示并流式读取回复、应答 Agent 权限请求、查看回合的文件变更。覆盖 pin 版本的全部 HTTP API（除一项弃用操作与四个 WebSocket 连接），提供依赖注入扩展包、System.Text.Json 源生成与 AOT 兼容声明，附带四个可运行示例应用。版本号跟随上游 opencode 发布节奏，仅支持最新版。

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

- 覆盖 pin 版本的完整 opencode HTTP API，类型化请求/响应与类型化异常
- 四种连接模式：私有服务器、已有服务器、后台服务、CLI 共享服务
- 依赖注入扩展包与五个按 API 区域拆分的子客户端
- System.Text.Json 源生成、无反射，net10.0/net11.0 声明 AOT 兼容

## 适用场景

- 在 C# 程序中驱动 opencode 会话并流式接收模型回复
- 构建本地仪表盘监控会话与审批权限请求
- 编写随服务器退出而报告状态的托管服务

## 场景标签

 · 领域:AI 生态工具/开发库

## 证据(README 行号)

> L5: > **Unofficial.** This project is not affiliated with or endorsed by the opencode team.
> L7: A typed .NET client for the opencode server: the HTTP API
> L10: agent's permission requests, and see what a turn changed. The SDK speaks the OpenCode 2.x API.

## 星数曲线

```mermaid
xychart-beta
    title "opencode-dotnet/opencode-sdk-dotnet 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-12", "2026-12-22", "2026-12-25"]
    y-axis "stars" 45 --> 49
    line [46, 47, 48, 48]
```

2026-11-26 46 → 2026-12-25 48（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `7fc07ba961f8` · [字段定义](../../DATASET.md)*
