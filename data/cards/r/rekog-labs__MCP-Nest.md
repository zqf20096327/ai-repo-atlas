# rekog-labs/MCP-Nest

⭐ 738 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/rekog-labs/MCP-Nest) · 组织维护

**NestJS 模块：将应用暴露为 MCP 服务器（工具/资源/提示词）**

@rekog/mcp-nest 是一个 NestJS 模块，用于以 MCP 协议暴露工具、资源与提示词。MCP 以 CustomTransportStrategy 形式运行，工具即 @MessagePattern 处理器，guards、pipes、interceptors、异常过滤器原生生效；支持 Streamable HTTP 与 STDIO 两种传输，单一端点同时服务 2025-era 与 2026-07-28 无状态协议版本；提供工具自动发现与 Zod 校验、逐工具授权、OAuth 与内置/外部授权服务器、Agent Skills（SEP-2640）发布。需 NestJS 11.1.4+，通过 npm 安装。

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

- MCP 作为 NestJS 微服务传输策略，guards/pipes/interceptors 原生作用于工具处理器
- Streamable HTTP 与 STDIO 双传输，双协议版本（2025-era + 2026-07-28）同端点并发服务
- 工具自动发现与 Zod 校验，逐工具细粒度授权，OAuth 与内置/外部授权服务器（Keycloak、Auth0）
- 支持 Elicitation、sampling、roots 及 Agent Skills（SEP-2640）发布

## 适用场景

- 把现有 NestJS 代码库的方法以 MCP 工具形式暴露给 AI 客户端
- 构建企业级 MCP 服务器并复用 NestJS 依赖注入与安全体系
- 为 AI agent 提供参数化的 MCP 资源与可复用提示词模板
- 通过 STDIO 运行仅供本地 agent 进程调用的 MCP 服务

## 场景标签

 · 领域:LLM 基础设施/MCP 服务器框架

## 证据(README 行号)

> L9: A NestJS module to effortlessly expose tools, resources, and prompts for AI, from your NestJS applications using the
> L15: - 🧩 **NestJS Microservice Strategy**: MCP runs as a `CustomTransportStrategy`, so tools/resources/prompts are real 
> L41: MCP-Nest needs NestJS 11.1.4 or later.

## 星数曲线

```mermaid
xychart-beta
    title "rekog-labs/MCP-Nest 星数(近 7 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-29", "2026-12-07", "2026-12-09", "2026-12-17", "2026-12-25"]
    y-axis "stars" 732 --> 739
    line [733, 734, 735, 736, 737, 738, 738]
```

2026-11-26 733 → 2026-12-25 738（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `eed754fb40bb` · [字段定义](../../DATASET.md)*
