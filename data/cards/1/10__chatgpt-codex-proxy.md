# 10/chatgpt-codex-proxy

⭐ 20 · Go · MIT · 推送 2026-11-17 · [GitHub](https://github.com/10/chatgpt-codex-proxy) · 个人维护

**将 Codex 账户转为 OpenAI/Anthropic 兼容 API 的多账户代理**

以 Go 编写的 API 代理层：对外暴露 OpenAI Chat Completions/Responses/Images 与 Anthropic Messages 端点，把请求翻译为 chatgpt.com 后端私有 Codex API 格式，并在多个登录账户间路由。支持 SSE/WebSocket 流式、自定义工具与结构化输出、设备登录添加账户，账户轮换支持 least_used/round_robin/sticky 策略并带冷却与配额感知。上游接口私有无文档、可能随时变更，定位为本地和小规模使用；配置仅通过环境变量，状态持久化于 Docker 卷。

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

- 同时暴露 OpenAI 与 Anthropic 两类端点，翻译为私有 Codex API
- 多账户轮换（least_used/round_robin/sticky）带冷却与配额感知
- 设备登录添加账户，无需抓取 cookie 或粘贴 token
- 支持 SSE、持久 WebSocket 与流式/非流式响应

## 适用场景

- 让任意 OpenAI 客户端通过本地代理调用 Codex 账户
- 为 Claude Code 配置自定义 base URL 接入 Codex 模型
- 在多个 Codex 账户间做配额轮换与冷却路由

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L17: Exposes OpenAI and Anthropic endpoints, translates each request into the private
> L28: - **Multi-account rotation** — least-used, round-robin, or sticky, with cooldowns and quota awareness.

## 星数曲线

```mermaid
xychart-beta
    title "10/chatgpt-codex-proxy 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-25", "2026-12-26"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-11-27 19 → 2026-12-26 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `133669f280ab` · [字段定义](../../DATASET.md)*
