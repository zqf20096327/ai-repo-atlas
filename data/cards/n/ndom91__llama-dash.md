# ndom91/llama-dash

⭐ 32 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/ndom91/llama-dash) · [官网](https://llama-dash.dev) · 个人维护

**自托管 llama-swap+llama.cpp 栈的仪表盘与 API 网关**

面向自托管本地 LLM 部署者的运维层：配合 llama-swap 与 llama.cpp，提供流量与 token 用量监控、成本估算、CPU/GPU 遥测、请求历史检查与 SQLite 持久化，支持加载/卸载模型、配置编辑与暂停推理。接入控制包括仪表盘登录、API key、速率限制、模型权限与 MCP 中继白名单；可重写模型名、注入系统提示并路由到本地模型或上游。同时可作为 HTTPS_PROXY 记录 agent 的连接元数据。通过 Docker Compose 或 Node 26+/pnpm 手动部署。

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

- 流量、token 用量、成本与 GPU 健康监控，支持混合 GPU 厂商遥测
- API key、速率限制、模型权限与路由规则等客户端访问控制
- 请求历史检查：payload 捕获、Zstandard 压缩、保留策略与 session 导出（JSONL/Markdown）
- Playground 测试 chat/图像/语音/转录/实时语音模型

## 适用场景

- 为自托管 llama.cpp 推理栈做统一监控与请求审计
- 用 API key 与权限控制管理多客户端接入
- 排查请求耗时、上下文窗口错误与冷启动问题
- 记录 agent 的网络连接行为（HTTPS_PROXY 元数据日志）

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L8: llama-dash is a dashboard and API gateway for your self-hosted llama-swap + llama.cpp stack. Manage models, inspect 
> L34: - Route requests to local models, peers, or direct upstreams. Rewrite model names, reject requests, inject credenti
> L72: The bundled stack runs llama-dash and llama-swap, with the dashboard and client API at `http://localhost:3000`. Cho

## 星数曲线

```mermaid
xychart-beta
    title "ndom91/llama-dash 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-22", "2026-12-23"]
    y-axis "stars" 29 --> 33
    line [30, 31, 32, 32]
```

2026-11-24 30 → 2026-12-23 32（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `60e04c77bb65` · [字段定义](../../DATASET.md)*
