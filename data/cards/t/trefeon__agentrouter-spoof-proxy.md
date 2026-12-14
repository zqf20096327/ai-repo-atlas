# trefeon/agentrouter-spoof-proxy

⭐ 72 · Go · MIT · 推送 2026-09-17 · [GitHub](https://github.com/trefeon/agentrouter-spoof-proxy) · 个人维护

**把 AgentRouter 的 Claude/OpenAI 模型暴露为本地 OpenAI 兼容 API 的反代**

Go 编写的反向代理，通过伪造第一方 CLI 请求头（默认 opencode，可配置 16 种 SPOOF_PROFILE）绕过 AgentRouter 的 WAF 并维护 acw_tc cookie，将上游模型以 OpenAI 兼容 API 暴露在本地 8318 端口。功能包括 SSE 流式转发、指数退避重试、模型健康自动摘除与 60 秒后台探测恢复、thinking 标签剥离、可选系统提示注入与 token 认证。单静态二进制无运行时依赖，附嵌入式管理面板，可生成多种客户端配置并集成 9Router。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- WAF 绕过：伪造 16 种 CLI 的请求头并维护 WAF cookie
- 模型健康自动摘除与 60 秒探测恢复
- Anthropic Messages 与 OpenAI Chat Completions 双格式代理
- 嵌入式管理面板：日志、客户端配置生成、每日签到

## 适用场景

- 把 AgentRouter 模型接入 9Router 等 OpenAI 兼容客户端
- 本地统一代理 Anthropic/OpenAI 格式请求并自动摘除故障模型
- 查看请求日志与 token 用量、从面板一键签到

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: Cross-platform reverse proxy in Go that bypasses the AgentRouter WAF by spoofing first-party CLI headers (default op
> L83: |**WAF bypass**|Spoofs first-party CLI headers (default **opencode**, configurable via `SPOOF_PROFILE`) and maintai
> L88: |**Auto model health**|Removes failing models from `/v1/models` so 9Router can fall back right away|

## 星数曲线

```mermaid
xychart-beta
    title "trefeon/agentrouter-spoof-proxy 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-14"]
    y-axis "stars" 71 --> 73
    line [72, 72]
```

2026-12-13 72 → 2026-12-14 72（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `968f51105431` · [字段定义](../../DATASET.md)*
