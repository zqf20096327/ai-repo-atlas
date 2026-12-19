# TsinHzl/kiro2cc-proxy

⭐ 367 · Rust · MIT · 推送 2026-12-19 · [GitHub](https://github.com/TsinHzl/kiro2cc-proxy) · 个人维护 · 中文 README

**把 Kiro 账号模型代理到 Claude Code/Codex 的转换网关**

用 Rust 编写的 API 代理服务：将标准 Anthropic Claude API 请求转换为 Kiro（AWS 的 AI 编程工具）的 API 请求，使 Claude Code、Codex CLI 及任意 OpenAI SDK 客户端可通过本地端点使用 Kiro 账号下的模型。支持 SSE 流式输出、extended thinking、function calling、Token 自动刷新、多账号故障转移与负载均衡、账号级 HTTP/SOCKS5 代理，并提供可选的 Web Admin 管理面板。需持有 Kiro 账号并导出 refreshToken；国内环境需配置本地代理端口。提供预编译包、源码构建、Docker Compose 与 systemd 等部署方式。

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

- 提供 Anthropic API 兼容与 OpenAI 兼容（/v1/chat/completions、/v1/responses）端点
- 多账号管理：优先级/均衡负载均衡、自动故障转移、单请求最多 9 次重试
- 支持 SSE 流式、extended thinking、function calling 与 WebSearch 工具转换
- 可选 Web Admin 面板：账号管理、余额查询、API Key 创建

## 适用场景

- 让 Claude Code 使用已登录 Kiro 账号上的模型
- 将 OpenAI SDK 客户端或 Codex CLI 接入 Kiro 模型
- 在服务器上以 Docker 部署多账号、负载均衡的模型代理

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: **将 Anthropic Claude API 请求转换为 Kiro API 请求的 Rust 代理服务**
> L29: |**🔌 Anthropic API 兼容**|完整支持 Anthropic Claude API 格式|
> L46: kiro2cc-proxy 是一个代理服务。它把标准的 Anthropic Claude API 请求转发给 Kiro（AWS 的 AI 编程工具），让你可以用 Claude Code使用Kiro账号的模型。

## 星数曲线

```mermaid
xychart-beta
    title "TsinHzl/kiro2cc-proxy 星数(近 16 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-19"]
    y-axis "stars" 356 --> 377
    line [357, 358, 360, 361, 365, 366, 367, 366, 369, 368, 370, 371, 374, 376, 369, 369]
```

2026-11-20 357 → 2026-12-19 369（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b1a28ff4e3bf` · [字段定义](../../DATASET.md)*
