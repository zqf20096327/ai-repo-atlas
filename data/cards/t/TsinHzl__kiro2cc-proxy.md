# TsinHzl/kiro2cc-proxy

⭐ 374 · Rust · MIT · 推送 2026-12-12 · [GitHub](https://github.com/TsinHzl/kiro2cc-proxy) · 个人维护 · 中文 README

**把 Kiro 账号的模型代理到 Claude Code/Codex 的转换服务**

用 Rust 编写的本地/服务器代理服务，将 Anthropic Claude API 请求转换为 Kiro（AWS 的 AI 编程工具）API 请求，使 Claude Code、Codex CLI 及任意 OpenAI SDK 客户端能调用 Kiro 账号内的模型。支持 SSE 流式输出、工具调用、extended thinking、Token 自动刷新、多账号优先级/均衡负载均衡与自动重试，内置可选 Web 管理面板用于账号管理、余额查询与 API Key 创建，可为每个账号配置 HTTP/SOCKS5 代理。提供预编译包、源码构建与 Docker Compose/systemd 部署方式，需持有 Kiro 账号；国内网络环境需配置本地代理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Anthropic API 兼容转换，提供 /v1/chat/completions 与 /v1/responses 端点
- 多账号支持，priority/balanced 两种负载均衡与自动故障转移
- OAuth Token 自动刷新，账号级 HTTP/SOCKS5 代理配置
- 预编译包、源码构建、Docker Compose、systemd 多种部署方式

## 适用场景

- 让 Claude Code 直接使用 Kiro 账号中的模型
- 将 Kiro 账号接入任意 OpenAI SDK 客户端或 Codex CLI
- 在服务器上用 Docker 部署多账号负载均衡的 API 代理

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: **将 Anthropic Claude API 请求转换为 Kiro API 请求的 Rust 代理服务**
> L30: |**🧬 OpenAI 兼容 / Codex CLI**|提供 `/v1/chat/completions` 与 `/v1/responses` 端点，可直接接入 Codex CLI 及任意 OpenAI SDK 客户端|
> L46: kiro2cc-proxy 是一个代理服务。它把标准的 Anthropic Claude API 请求转发给 Kiro（AWS 的 AI 编程工具），让你可以用 Claude Code使用Kiro账号的模型。

## 星数曲线

```mermaid
xychart-beta
    title "TsinHzl/kiro2cc-proxy 星数(近 16 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14"]
    y-axis "stars" 354 --> 375
    line [355, 356, 357, 358, 360, 361, 365, 366, 367, 366, 369, 368, 370, 371, 374, 374]
```

2026-11-18 355 → 2026-12-14 374（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `4fe597c4afad` · [字段定义](../../DATASET.md)*
