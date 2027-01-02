# TsinHzl/kiro2cc-proxy

⭐ 375 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/TsinHzl/kiro2cc-proxy) · 个人维护 · 中文 README

**把 Kiro 账号模型代理给 Claude Code 与 OpenAI 客户端的 Rust 服务**

将 Anthropic Claude API 与 OpenAI 格式请求转换为 Kiro API 请求的 Rust 代理服务，使用户能在 Claude Code、Codex CLI 等客户端中使用 Kiro 账号上的模型。提供 SSE 流式输出、extended thinking、function calling、Token 自动刷新、多账号负载均衡与自动故障转移，并带可选的 Web 管理面板。要求持有 Kiro 账号并导出凭证；国内使用需配置本地 HTTP/SOCKS5 代理，否则 Claude 模型请求返回 INVALID_MODEL_ID。README 附免责声明，声明与 AWS/Kiro/Anthropic 官方无关。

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

- Anthropic API 与 OpenAI API 双格式兼容端点（/v1/chat/completions、/v1/responses）
- 多账号优先级/均衡负载均衡，单请求最多重试 9 次
- 账号级 HTTP/SOCKS5 代理配置与 OAuth Token 自动刷新
- 可选 Admin 网页面板，支持账号管理与 API Key 创建

## 适用场景

- 在 Claude Code 中使用 Kiro 账号的模型额度
- 用 Codex CLI 或任意 OpenAI SDK 客户端接入 Kiro 模型
- 团队多账号场景下做负载均衡与故障转移
- 通过 Web 面板集中管理 Kiro 账号与 API Key

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: **将 Anthropic Claude API 请求转换为 Kiro API 请求的 Rust 代理服务**
> L44: kiro2cc-proxy 是一个代理服务。它把标准的 Anthropic Claude API 请求转发给 Kiro（AWS 的 AI 编程工具），让你可以用 Claude Code使用Kiro账号的模型。
> L46: > 一句话说明白，就是：它能把登录的Kiro账号上的模型代理到claude code上进行使用。否则的话就只能在Kiro IDE或者Kiro Cli上使用。

## 星数曲线

```mermaid
xychart-beta
    title "TsinHzl/kiro2cc-proxy 星数(近 15 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 366 --> 377
    line [369, 368, 370, 371, 374, 376, 369, 367, 368, 371, 372, 373, 374, 375, 375]
```

2026-12-04 369 → 2027-01-02 375（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `d63165d08d3b` · [字段定义](../../DATASET.md)*
