# TsinHzl/kiro2cc-proxy

⭐ 370 · Rust · MIT · 推送 2026-12-07 · [GitHub](https://github.com/TsinHzl/kiro2cc-proxy) · 个人维护 · 中文 README

**把 Kiro 账号的模型代理给 Claude Code 与 Codex CLI 使用的网关**

Rust 编写的代理服务：将 Anthropic Claude API 格式请求转换为 Kiro API 请求，并提供 OpenAI 兼容的 /v1/chat/completions 与 /v1/responses 端点，接入 Claude Code、Codex CLI 及 OpenAI SDK 客户端。机制上支持 SSE 流式输出、Token 自动刷新、多账号优先级故障转移与均衡负载、单请求最多 9 次重试、账号级 HTTP/SOCKS5 代理，附带可选的 Web Admin 管理面板用于账号与余额管理。国内网络环境需配置本地代理方可访问 Claude 模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Anthropic API 与 OpenAI 兼容双端点，接入 Claude Code 与 Codex CLI
- 多账号支持与 priority/balanced 两种负载均衡模式，单请求最多重试 9 次
- SSE 流式输出、前缀缓存、extended thinking 与 function calling 支持
- 可选 Admin Web 面板：Social 登录/设备码授权、账号管理与余额查询

## 适用场景

- 让 Claude Code 使用 Kiro 账号里的模型而不必在 Kiro IDE 中操作
- 为团队提供多账号负载均衡的统一 API 网关
- 在 Docker Compose 服务器上部署自用代理服务

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: **将 Anthropic Claude API 请求转换为 Kiro API 请求的 Rust 代理服务**
> L29: |**🔌 Anthropic API 兼容**|完整支持 Anthropic Claude API 格式|
> L30: |**🧬 OpenAI 兼容 / Codex CLI**|提供 `/v1/chat/completions` 与 `/v1/responses` 端点，可直接接入 Codex CLI 及任意 OpenAI SDK 客户端|

## 星数曲线

```mermaid
xychart-beta
    title "TsinHzl/kiro2cc-proxy 星数(近 13 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-08"]
    y-axis "stars" 354 --> 370
    line [355, 356, 357, 358, 360, 361, 365, 366, 367, 366, 369, 368, 368]
```

2026-11-18 355 → 2026-12-08 368（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `e714991e17c7` · [字段定义](../../DATASET.md)*
