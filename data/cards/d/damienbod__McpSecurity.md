# damienbod/McpSecurity

⭐ 24 · C# · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/damienbod/McpSecurity) · [官网](https://mcpoauthsecurity-hag0drckepathyb6.westeurope-01.azurewebsites.net/.well-known/oauth-protected-resource) · 个人维护

**.NET 开发者的 MCP OAuth 安全实现示例与资源集**

围绕 Model Context Protocol 的 OAuth 认证、授权与安全流程的研究型仓库：提供基于 Entra ID 与 Duende identity provider 的 MCP 服务器/客户端安全实现示例，包含 4 种授权流类型、基于 Microsoft.Extensions.AI 的 function calling 演示和 Sales Assistant 演示（内含客户端侧写入审批机制），并汇集规范、博客、课程等参考链接。面向需要为 MCP 实现安全认证的 .NET 开发者。运行依赖 .NET 与 Entra ID 应用注册。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 4 种 MCP OAuth 授权流：Simple、On Behalf Of、Multi Client、Multi Client Multi Server
- MEAI function calling 演示含 approval、progressive-discovery 等 11 种启动配置
- Sales Assistant 演示带客户端强制写入审批与模拟客户/订单工具集
- 提供 Entra ID 应用注册的 ClientID/Scope 配置清单

## 适用场景

- 为 .NET MCP 服务器接入 Entra ID OAuth 认证授权
- 学习 MCP 客户端工具调用的审批与渐进发现模式
- 查阅 MCP 安全规范与授权实现参考资料

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: Model context protocol (MCP) OAuth, security, authorization, authentication flows
> L67: `src/FunctionCallingDemo` shows the function calling settings of MEAI, one demo per launch profile:
> L82: Run: `dotnet run --project src/FunctionCallingDemo -- parallel`

## 星数曲线

```mermaid
xychart-beta
    title "damienbod/McpSecurity 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-26", "2026-12-20"]
    y-axis "stars" 20 --> 25
    line [21, 22, 24, 24]
```

2026-11-21 21 → 2026-12-20 24（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `979da3fc7989` · [字段定义](../../DATASET.md)*
