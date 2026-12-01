# guilhermebkel/antigravity-connector

⭐ 3 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/guilhermebkel/antigravity-connector) · [官网](http://antigravity-connector.guilherr.me/) · 个人维护

**把 Google AI Pro 订阅转为 OpenAI 兼容 API 与 MCP 服务**

通过 Docker 容器运行的服务器：每次调用以子进程方式运行官方 Antigravity CLI（agy），不读取或转发登录 token，对外提供 OpenAI 兼容 API（/v1 聊天、图片生成、模型列表）与 MCP 端点（/mcp，Streamable HTTP）。MCP 工具含 web_search、generate_image、research、browse、transcribe_audio、analyse_video 等。共享全局队列（默认并发 4）与按类型的每日限额，登录信息与调用日志存于卷中，默认仅监听 127.0.0.1，路由需 Bearer API_KEY。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容 API 与 MCP 端点（Streamable HTTP）双接入方式
- 每次调用以子进程运行官方 agy CLI，服务端不接触登录 token
- 全局并发队列与按类型每日限额作为订阅用量控制
- 调用日志（SQLite）与登录态通过 Docker 卷持久化

## 适用场景

- 在 VPS 上自托管，让任意 OpenAI 兼容客户端使用 Google AI Pro 订阅
- 给 Claude、Cursor 等 MCP 客户端添加联网搜索、图像生成等工具
- 个人低用量场景下通过 HTTPS 代理访问订阅内的模型能力

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Use your Google AI Pro subscription as an OpenAI-compatible API and as MCP tools, from one Docker container on your
> L14: `antigravity-connector` does the one thing that keeps traffic coming from the official client: it runs the `agy` bi
> L26: An OpenAI-compatible API under `/v1` (chat with and without streaming, models, images) and an MCP server under `/mc

## 星数曲线

```mermaid
xychart-beta
    title "guilhermebkel/antigravity-connector 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-30 3 → 2026-12-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `73c5cdc725ed` · [字段定义](../../DATASET.md)*
