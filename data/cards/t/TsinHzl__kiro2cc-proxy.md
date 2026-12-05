# TsinHzl/kiro2cc-proxy

⭐ 369 · Rust · MIT · 推送 2026-12-03 · [GitHub](https://github.com/TsinHzl/kiro2cc-proxy) · 个人维护 · 中文 README

**把 Kiro 账号模型代理为 Anthropic API 供 Claude Code/Codex 使用的 Rust 代理**

用 Rust 编写的代理服务，将标准 Anthropic Claude API 请求转换为 Kiro（AWS 的 AI 编程工具）API 请求，使登录的 Kiro 账号模型可以在 Claude Code、Codex CLI 及任意 OpenAI SDK 客户端中使用。提供 SSE 流式输出、前缀缓存、function calling、WebSearch 工具转换、OAuth Token 自动刷新、多账号故障转移与负载均衡、智能重试，并带可选的 Web Admin 管理面板。部署方式包括预编译包、源码构建、Docker Compose 与 systemd；国内用户需配置本地 HTTP/SOCKS5 代理。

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

- Anthropic API 与 OpenAI 兼容端点（/v1/chat/completions、/v1/responses）
- 多账号支持，按 priority/balanced 两种模式负载均衡与故障转移
- SSE 流式输出、extended thinking、tool use 与 WebSearch 工具转换
- 可选 Web Admin 面板：账号管理、KAM JSON 导入、余额查询

## 适用场景

- 让 Claude Code 使用 Kiro 账号上的模型
- 接入 Codex CLI 或任意 OpenAI SDK 客户端
- 多账号池化管理并自动重试与切换
- 在服务器上以 Docker/systemd 方式长期运行代理服务

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: **将 Anthropic Claude API 请求转换为 Kiro API 请求的 Rust 代理服务**
> L28: |**🧬 OpenAI 兼容 / Codex CLI**|提供 `/v1/chat/completions` 与 `/v1/responses` 端点，可直接接入 Codex CLI 及任意 OpenAI SDK 客户端|
> L44: kiro2cc-proxy 是一个代理服务。它把标准的 Anthropic Claude API 请求转发给 Kiro（AWS 的 AI 编程工具），让你可以用 Claude Code使用Kiro账号的模型。

## 星数曲线

```mermaid
xychart-beta
    title "TsinHzl/kiro2cc-proxy 星数(近 12 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05"]
    y-axis "stars" 354 --> 370
    line [355, 356, 357, 358, 360, 361, 365, 366, 367, 366, 369, 369]
```

2026-11-18 355 → 2026-12-05 369（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `555b507e48ca` · [字段定义](../../DATASET.md)*
