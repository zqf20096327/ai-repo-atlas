# rekog-labs/MCP-Nest

⭐ 735 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/rekog-labs/MCP-Nest) · 组织维护

**给 NestJS 开发者把应用能力暴露为 MCP 服务器的模块**

以 NestJS 微服务传输策略实现的 MCP 服务器模块：将工具、资源、提示词定义为 @McpController 类与 @MessagePattern 处理器，复用 NestJS 依赖注入、guards、pipes、interceptors 与异常过滤器。支持 Streamable HTTP 与 STDIO 两种传输，同一端点并发服务 2025-era 协议与 2026-07-28 无状态修订版；提供 Zod 校验的工具发现、资源模板、提示模板、Skills（SEP-2640）、OAuth 守卫鉴权与内置/外部授权服务器接入。通过 npm 安装，依赖 @modelcontextprotocol 官方包与 zod。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 作为 CustomTransportStrategy 运行，guards/pipes/interceptors 原生作用于工具处理器
- Streamable HTTP 与 STDIO 双传输，同一端点并发服务两代协议版本
- 工具自动发现与 Zod 校验，支持 elicitation、sampling、进度上报等多轮交互
- 基于 Guard 的认证授权，内置（Beta）与外部（Keycloak、Auth0）授权服务器两种方式

## 适用场景

- 把现有 NestJS 服务的业务方法以 MCP 工具形式暴露给 AI 客户端
- 构建需要细粒度鉴权的企业级 MCP 服务器
- 以 STDIO 模式将 NestJS 应用接入本地 MCP 客户端

## 场景标签

 · 领域:LLM 基础设施/MCP 服务端框架

## 证据(README 行号)

> L9: A NestJS module to effortlessly expose tools, resources, and prompts for AI, from your NestJS applications using the
> L11: With `@rekog/mcp-nest` you define tools, resources, and prompts in a way that's familiar in NestJS and leverage the
> L15: - 🧩 **NestJS Microservice Strategy**: MCP runs as a `CustomTransportStrategy`, so tools/resources/prompts are real 

## 星数曲线

```mermaid
xychart-beta
    title "rekog-labs/MCP-Nest 星数(近 11 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-16", "2026-11-23", "2026-11-27", "2026-11-29", "2026-11-30"]
    y-axis "stars" 720 --> 736
    line [724, 725, 726, 721, 732, 733, 734, 733, 734, 735, 735]
```

2026-10-28 724 → 2026-11-30 735（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `65b67daa5936` · [字段定义](../../DATASET.md)*
