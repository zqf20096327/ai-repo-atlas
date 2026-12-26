# ndom91/llama-dash

⭐ 32 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/ndom91/llama-dash) · [官网](https://llama-dash.dev) · 个人维护

**本地 llama.cpp/llama-swap 栈的仪表盘与 API 网关**

为自托管 llama-swap + llama.cpp 栈提供仪表盘与 API 网关：监控流量、token 用量、成本估算与 CPU/GPU 健康via Prometheus 指标；管理模型加载/卸载与配置；通过仪表盘登录、API key、速率限制与模型权限控制客户端访问；支持请求历史检索、payload 捕获（Zstandard 压缩、三级保留策略）、会话导出 JSONL/Markdown；还可作为 HTTPS_PROXY 记录 agent 连接元数据（默认关闭）。Docker Compose 提供 AMD/Vulkan 与 NVIDIA/CUDA 两种栈，另支持手动 Node 26+ / pnpm 部署。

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

- 请求/用量/成本/GPU 健康监控与 Prometheus /metrics 端点
- API key、速率限制、模型权限与 MCP relay 允许列表的访问控制
- 请求剖析：上下文窗口错误、prompt cache 复用、speculative draft 接受率等诊断
- 兼作 HTTPS_PROXY 记录 agent 隧道元数据（不拦截 TLS）

## 适用场景

- 统一管理本地 llama-swap 多模型栈并查看流量与成本
- 为多个客户端分配 API key 并限制模型访问与速率
- 诊断慢请求：冷启动、上下文溢出、缓存命中与预填充开销
- 审计 agent 网络连接（仅元数据，不解密内容）

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8: llama-dash is a dashboard and API gateway for your self-hosted llama-swap + llama.cpp stack. Manage models, inspect 
> L31: - Control access with dashboard login, API keys, rate limits, model permissions, and MCP relay allow-lists.

## 星数曲线

```mermaid
xychart-beta
    title "ndom91/llama-dash 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-22", "2026-12-26"]
    y-axis "stars" 30 --> 33
    line [31, 32, 32]
```

2026-11-27 31 → 2026-12-26 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `47b5e5e22257` · [字段定义](../../DATASET.md)*
