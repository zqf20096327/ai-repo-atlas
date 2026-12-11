# TsinHzl/kiro2cc-proxy

⭐ 371 · Rust · MIT · 推送 2026-12-09 · [GitHub](https://github.com/TsinHzl/kiro2cc-proxy) · 个人维护 · 中文 README

**把 Kiro 账号模型代理给 Claude Code 与 Codex 使用的 Rust 代理服务**

将 Anthropic Claude API 请求转换为 Kiro API 请求的本地代理服务，使登录的 Kiro 账号模型可在 Claude Code、Codex CLI 及任意 OpenAI SDK 客户端中使用。提供 /v1/chat/completions 与 /v1/responses 端点、SSE 流式输出、工具调用、extended thinking、Token 自动刷新、多账号故障转移与负载均衡，附可选 Web 管理面板。使用前提为 Kiro 账号及其导出的 refreshToken；国内环境需配置本地 HTTP/SOCKS5 代理。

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

- Anthropic API 兼容并提供 OpenAI 兼容端点（/v1/chat/completions、/v1/responses）
- 多账号管理与优先级/均衡两种负载均衡模式，Token 自动刷新
- 支持 SSE 流式输出、function calling、extended thinking 与 WebSearch 转换
- macOS/Windows 预编译包、Docker Compose、systemd、源码构建多种部署方式

## 适用场景

- 在 Claude Code 中使用 Kiro 账号上的模型
- 将 Codex CLI 或 OpenAI SDK 客户端接入 Kiro 模型
- 为多个 Kiro 账号配置故障转移与负载均衡
- 在服务器上以 Docker 部署并管理 API Key 与用量

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: **将 Anthropic Claude API 请求转换为 Kiro API 请求的 Rust 代理服务**
> L29: |**🔌 Anthropic API 兼容**|完整支持 Anthropic Claude API 格式|
> L46: kiro2cc-proxy 是一个代理服务。它把标准的 Anthropic Claude API 请求转发给 Kiro（AWS 的 AI 编程工具），让你可以用 Claude Code使用Kiro账号的模型。

## 星数曲线

```mermaid
xychart-beta
    title "TsinHzl/kiro2cc-proxy 星数(近 15 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 354 --> 372
    line [355, 356, 357, 358, 360, 361, 365, 366, 367, 366, 369, 368, 370, 371, 371]
```

2026-11-18 355 → 2026-12-11 371（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `67894b48ec3d` · [字段定义](../../DATASET.md)*
