# Abhi5h3k/cursorpipe

⭐ 10 · Python · 推送 2026-06-30 · [GitHub](https://github.com/Abhi5h3k/cursorpipe) · 个人维护

**把 Cursor 订阅模型包装成 OpenAI 兼容 HTTP API 的服务器**

基于 Cursor Agent CLI 的异步 Python 客户端与 OpenAI 兼容 HTTP 服务器，通过 ACP 协议把 Cursor 订阅内的模型以 chat completions 接口暴露出来，支持 SSE 流式、持久会话、按调用选择模型与 thinking 模式。提供 Docker、pip 安装的服务器、Python 库三种使用方式，认证支持 API key 或 agent login。运行需先安装 Cursor Agent CLI，v2 版本要求 CURSOR_API_KEY。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容端点 /v1/chat/completions 与 /v1/models，支持 SSE 流式
- ACP 持久会话与 subprocess 按调用路由模型的双传输策略
- Docker Compose 一键自托管，带 /health 健康检查
- Python 异步客户端提供 warmup 连接池与活跃请求计数

## 适用场景

- 把已有 Cursor 订阅的模型接入 LangChain/Open WebUI 等支持 OpenAI 协议的工具
- 在 Python 中以异步客户端方式调用会话与流式输出
- 企业内网自托管一个 OpenAI 兼容的模型网关

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L11: **Async Python client and OpenAI-compatible HTTP server for the Cursor Agent CLI** — pipe prompts to frontier LLMs 
> L29: Turn your Cursor subscription into a self-hosted LLM API with one command. Works with **any language**, **any frame
> L64: Works out of the box with OpenAI SDK, LangChain, LiteLLM, Open WebUI, LobeChat, Vercel AI SDK, and anything that sp

## 星数曲线

```mermaid
xychart-beta
    title "Abhi5h3k/cursorpipe 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-15"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-14 10 → 2026-12-15 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `2a6494b9637b` · [字段定义](../../DATASET.md)*
