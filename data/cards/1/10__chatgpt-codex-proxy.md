# 10/chatgpt-codex-proxy

⭐ 20 · Go · MIT · 推送 2026-12-27 · [GitHub](https://github.com/10/chatgpt-codex-proxy) · 个人维护

**把 Codex 账号转成 OpenAI/Anthropic 兼容 API 的多账号代理**

用 Go 编写的 API 代理服务器，将 OpenAI Chat Completions/Responses/Images 与 Anthropic Messages 形状的请求翻译为 chatgpt.com 私有 Codex 后端格式，并在多个已登录 Codex 账号间路由。提供设备登录添加账号、多账号轮换（least_used/round_robin/sticky，带冷却与配额感知）、SSE/WebSocket 流式输出、工具调用与结构化输出。需 Docker 或 Go 1.26+ 运行，配置仅通过环境变量。README 明确说明上游 API 为私有未文档化接口，面向本地与小规模使用。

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

- 暴露 OpenAI 与 Anthropic 两套 API 端点，翻译为私有 Codex 格式
- 多账号轮换：least_used、round_robin、sticky，带冷却与配额感知
- 设备登录添加账号，无需 cookie 抓取或粘贴 token
- 全链路流式：SSE、Responses 持久 WebSocket 或普通 JSON

## 适用场景

- 让 OpenAI/Anthropic 客户端通过本地代理访问 Codex 账号
- 在多个 Codex 账号间自动轮换分配请求
- 本地或小规模部署自用 API 网关

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L17: Exposes OpenAI and Anthropic endpoints, translates each request into the private
> L18: `chatgpt.com/backend-api/codex/*` format, and routes it across your logged-in
> L28: - **Multi-account rotation** — least-used, round-robin, or sticky, with cooldowns and quota awareness.

## 星数曲线

```mermaid
xychart-beta
    title "10/chatgpt-codex-proxy 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-25", "2026-12-29"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-11-30 19 → 2026-12-29 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `80d1d276c29c` · [字段定义](../../DATASET.md)*
