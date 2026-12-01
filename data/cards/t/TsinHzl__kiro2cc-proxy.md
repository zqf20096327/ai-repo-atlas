# TsinHzl/kiro2cc-proxy

⭐ 367 · Rust · MIT · 推送 2026-11-29 · [GitHub](https://github.com/TsinHzl/kiro2cc-proxy) · 个人维护 · 中文 README

**把 Kiro 账号的模型代理给 Claude Code 与 Codex CLI 的 Rust 代理服务**

以 Rust 编写的本地/服务器代理服务，将 Anthropic Claude API 格式请求转换为 Kiro API 请求，使登录的 Kiro 账号模型可在 Claude Code、Codex CLI 及任意 OpenAI SDK 客户端中调用。提供 /v1/chat/completions 与 /v1/responses 端点、SSE 流式输出、前缀缓存、WebSearch 工具转换、extended thinking 与 function calling；支持多账号优先级故障转移、负载均衡、Token 自动刷新与账号级 HTTP/SOCKS5 代理，附带可选 Web 管理面板。使用需自有 Kiro 账号，国内网络需配置本地代理。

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

- Anthropic API 兼容与 OpenAI /v1/chat/completions、/v1/responses 端点
- SSE 流式输出与前缀缓存
- 多账号优先级故障转移与 balanced/priority 负载均衡
- 可选 Web 管理面板：账号管理、余额查询、API Key 创建

## 适用场景

- 在 Claude Code 中使用 Kiro 账号上的模型
- 让 OpenAI SDK 客户端和 Codex CLI 通过代理调用 Kiro 模型
- 多账号轮询与故障转移的本地 LLM API 网关

## 场景标签

`模型网关` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: **将 Anthropic Claude API 请求转换为 Kiro API 请求的 Rust 代理服务**
> L28: |**🧬 OpenAI 兼容 / Codex CLI**|提供 `/v1/chat/completions` 与 `/v1/responses` 端点，可直接接入 Codex CLI 及任意 OpenAI SDK 客户端|
> L44: kiro2cc-proxy 是一个代理服务。它把标准的 Anthropic Claude API 请求转发给 Kiro（AWS 的 AI 编程工具），让你可以用 Claude Code使用Kiro账号的模型。

## 星数曲线

```mermaid
xychart-beta
    title "TsinHzl/kiro2cc-proxy 星数(近 10 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-01"]
    y-axis "stars" 354 --> 368
    line [355, 356, 357, 358, 360, 361, 365, 366, 367, 367]
```

2026-11-18 355 → 2026-12-01 367（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `4e53c82276e0` · [字段定义](../../DATASET.md)*
