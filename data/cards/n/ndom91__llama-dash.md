# ndom91/llama-dash

⭐ 31 · TypeScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/ndom91/llama-dash) · [官网](https://llama-dash.dev) · 个人维护

**为本地 llama-swap/llama.cpp 栈提供仪表盘与 API 网关**

面向自托管 llama-swap + llama.cpp 组合的仪表盘与 API 网关：监控流量、token 用量、成本估算与 CPU/GPU 健康状况；支持加载/卸载模型、暂停推理（llama-swap v268+）与编辑校验后的配置；通过登录、API key、限速、模型权限与 MCP 中继白名单控制客户端访问；支持路由到本地模型、对等节点或上游，并可改写模型名、注入凭据或系统提示词；内置 playground 可测试聊天、图像、语音、转录与实时语音模型。提供 Docker Compose 与手动（Node 26+/pnpm）两种部署方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 流量、token 用量、成本估算与 GPU 健康监控
- API key、限速、模型权限与 MCP 中继白名单的访问控制
- 路由到本地模型/对等节点/上游，支持模型名改写与凭据注入
- playground 测试聊天、图像、语音、转录与实时语音模型

## 适用场景

- 为本地 llama.cpp 推理栈提供统一管理入口
- 给多个客户端分配 API key 并设置速率与模型权限
- 排查请求历史中的延迟、token 与路由细节

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8: llama-dash is a dashboard and API gateway for your self-hosted llama-swap + llama.cpp stack. Manage models, inspect 
> L22: - Control access with dashboard login, API keys, rate limits, model permissions, and MCP relay allow-lists.

## 星数曲线

```mermaid
xychart-beta
    title "ndom91/llama-dash 星数(近 4 点)"
    x-axis ["2026-11-11", "2026-11-13", "2026-11-25", "2026-12-10"]
    y-axis "stars" 28 --> 32
    line [29, 30, 31, 31]
```

2026-11-11 29 → 2026-12-10 31（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `08c27369c019` · [字段定义](../../DATASET.md)*
