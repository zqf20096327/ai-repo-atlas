# TsinHzl/kiro2cc-proxy

⭐ 374 · Rust · MIT · 推送 2026-12-28 · [GitHub](https://github.com/TsinHzl/kiro2cc-proxy) · 个人维护 · 中文 README

**把 Kiro 账号模型代理为 Anthropic/OpenAI API 的 Rust 服务**

Rust 编写的代理服务，将 Anthropic Claude API 与 OpenAI 格式请求转换为 Kiro API 请求，使持有 Kiro 账号的用户可在 Claude Code、Codex CLI 等客户端中使用 Kiro 支持的模型。机制上提供 SSE 流式输出、WebSearch 工具转换、extended thinking、function calling、OAuth Token 自动刷新、多账号优先级/均衡负载均衡与重试，并带可选 Web 管理面板。国内用户需配置本地 HTTP/SOCKS5 代理。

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

- Anthropic API 兼容与 /v1/chat/completions、/v1/responses 端点
- 多账号优先级/均衡负载均衡与自动故障转移
- OAuth Token 自动刷新与账号级 HTTP/SOCKS5 代理
- 可选 Admin Web 面板管理账号与 API Key

## 适用场景

- 在 Claude Code 中使用 Kiro 账号上的模型
- 让 OpenAI SDK 客户端和 Codex CLI 走 Kiro 模型
- 多账号轮询分摊请求并自动切换失效账号

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: **将 Anthropic Claude API 请求转换为 Kiro API 请求的 Rust 代理服务**
> L28: |**🧬 OpenAI 兼容 / Codex CLI**|提供 `/v1/chat/completions` 与 `/v1/responses` 端点，可直接接入 Codex CLI 及任意 OpenAI SDK 客户端|
> L44: kiro2cc-proxy 是一个代理服务。它把标准的 Anthropic Claude API 请求转发给 Kiro（AWS 的 AI 编程工具），让你可以用 Claude Code使用Kiro账号的模型。

## 星数曲线

```mermaid
xychart-beta
    title "TsinHzl/kiro2cc-proxy 星数(近 15 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-30"]
    y-axis "stars" 365 --> 377
    line [367, 366, 369, 368, 370, 371, 374, 376, 369, 367, 368, 371, 372, 373, 374]
```

2026-12-01 367 → 2026-12-30 374（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `86327a97d017` · [字段定义](../../DATASET.md)*
