# ndom91/llama-dash

⭐ 31 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/ndom91/llama-dash) · [官网](https://llama-dash.dev) · 个人维护

**为本地 llama-swap + llama.cpp 栈提供仪表盘与 API 网关**

llama-dash 以 Docker 镜像或 Node/pnpm 源码方式运行，为自托管的 llama-swap + llama.cpp 部署提供统一管理入口：监控流量、token 用量、成本估算与 CPU/GPU 健康状态，查看带过滤与导出（JSONL/Markdown）的请求历史，加载/卸载模型并通过 llama-swap 暂停推理；同时充当 API 网关，提供登录、API key、速率限制、模型权限、路由重写与凭据注入，并可作为 HTTPS_PROXY 记录 agent 连接元数据（默认关闭、不解密内容）。依赖 llama-swap 运行推理，自身只存元数据与捕获的 payload。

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

- 仪表盘 + API 网关双角色：API key、速率限制、模型权限、MCP relay 白名单
- 请求历史：过滤/排序/会话导出（JSONL/Markdown），payload 用 Zstandard 压缩并有保留策略
- Playground 可测试文本、图像、语音、转写与 realtime 语音模型
- HTTPS_PROXY 模式记录 agent 连接元数据（仅元数据，不做 TLS 拦截）

## 适用场景

- 统一管理本地 llama-swap/llama.cpp 的模型加载与配置
- 给多个客户端分发带权限与速率限制的 API key
- 排查请求路由、延迟与 token 用量问题
- 记录并审计各 agent 实际连接了哪些主机

## 场景标签

`LLM 可观测性` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8: llama-dash is a dashboard and API gateway for your self-hosted llama-swap + llama.cpp stack. Manage models, inspect 
> L29: - Control access with dashboard login, API keys, rate limits, model permissions, and MCP relay allow-lists.

## 星数曲线

```mermaid
xychart-beta
    title "ndom91/llama-dash 星数(近 3 点)"
    x-axis ["2026-11-20", "2026-11-25", "2026-12-19"]
    y-axis "stars" 29 --> 32
    line [30, 31, 31]
```

2026-11-20 30 → 2026-12-19 31（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `5acee5b2f726` · [字段定义](../../DATASET.md)*
