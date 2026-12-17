# TsinHzl/kiro2cc-proxy

⭐ 369 · Rust · MIT · 推送 2026-12-15 · [GitHub](https://github.com/TsinHzl/kiro2cc-proxy) · 个人维护 · 中文 README

**把 Kiro 账号的模型代理给 Claude Code 与 Codex CLI 使用的 Rust 代理服务**

Rust 编写的本地代理服务，将 Anthropic Claude API 格式请求转换为 Kiro（AWS 的 AI 编程工具）API 请求，并提供 OpenAI 兼容的 /v1/chat/completions 与 /v1/responses 端点供 Codex CLI 等客户端接入。功能包括 SSE 流式输出、WebSearch 工具转换、Token 自动刷新、多账号优先级故障转移与负载均衡、重试、extended thinking、function calling，以及可选的 Web Admin 管理面板和账号级 HTTP/SOCKS5 代理。需持有 Kiro 账号并导出凭据；国内用户须配置本地代理否则请求返回 INVALID_MODEL_ID。提供预编译包、源码构建、Docker Compose 与 systemd 多种部署方式。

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

- Anthropic API 兼容与 OpenAI 兼容双端点，接入 Claude Code 与 Codex CLI
- 多账号支持，按优先级故障转移与 balanced/priority 负载均衡
- Token 自动刷新、智能重试、SSE 流式输出与工具调用
- 可选 Web Admin 面板：账号管理、余额查询、API Key 创建

## 适用场景

- 在 Claude Code 中使用 Kiro 账号上的模型
- 用 Codex CLI 或任意 OpenAI SDK 客户端接入 Kiro 模型
- 多账号负载均衡与故障转移的本地 API 网关搭建

## 场景标签

`模型网关` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: **将 Anthropic Claude API 请求转换为 Kiro API 请求的 Rust 代理服务**
> L46: kiro2cc-proxy 是一个代理服务。它把标准的 Anthropic Claude API 请求转发给 Kiro（AWS 的 AI 编程工具），让你可以用 Claude Code使用Kiro账号的模型。
> L29: |**🔌 Anthropic API 兼容**|完整支持 Anthropic Claude API 格式|

## 星数曲线

```mermaid
xychart-beta
    title "TsinHzl/kiro2cc-proxy 星数(近 18 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 353 --> 378
    line [355, 356, 357, 358, 360, 361, 365, 366, 367, 366, 369, 368, 370, 371, 374, 376, 369, 369]
```

2026-11-18 355 → 2026-12-17 369（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `a7d722ecb0f5` · [字段定义](../../DATASET.md)*
