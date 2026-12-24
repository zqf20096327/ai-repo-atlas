# reshaprio/reshapr

⭐ 185 · Java · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/reshaprio/reshapr) · [官网](https://reshapr.io) · 组织维护

**把现有 API 转为 MCP 工具的运行时，供 agent 接入**

reShapr 是一个开源运行时，将既有 REST/GraphQL/gRPC 服务转换为受治理、可发现、上下文优化的 MCP 工具，无需重写 API 或为每个 API 单独写 MCP 服务器。核心机制是 Context Control：在载荷到达 LLM 前过滤和精简，缓解 Context Overload 导致的 token 浪费。通过 CLI 导入 OpenAPI 契约即生成 MCP Server，本地以 Docker 容器运行控制平面，需 Node.js。提供在线沙盒与本地部署两种方式，面向 API 开发者与 AI agent 基础设施建设者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将 REST/GraphQL/gRPC API 自动转换为 MCP 工具
- Context Control 在载荷到达 LLM 前过滤与精简
- 导入现有契约即可生成 MCP Server，零重写
- CLI 一条命令拉起 Docker 全家桶，含控制平面

## 适用场景

- 把公司既有 API 开放给 AI agent 调用
- 精简传给 LLM 的接口响应以节省 token
- 统一管理多个 API 的 MCP 暴露而不用逐个写 server

## 场景标签

 · 领域:AI 基础设施/API-MCP 转换

## 证据(README 行号)

> L17: **reShapr** is the open source runtime that turns your existing APIs AI-Native, without rebuilding them. It bridges
> L39: * Zero Rewrite: Import an existing contract and get working MCP tools in minutes, with no bespoke MCP server per AP
> L62: Assuming you have Docker installed, you can run the platform locally with the following command:

## 星数曲线

```mermaid
xychart-beta
    title "reshaprio/reshapr 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-12-03", "2026-12-04", "2026-12-16", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 179 --> 186
    line [180, 181, 182, 183, 184, 185, 185]
```

2026-11-25 180 → 2026-12-24 185（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `c24abdd32025` · [字段定义](../../DATASET.md)*
