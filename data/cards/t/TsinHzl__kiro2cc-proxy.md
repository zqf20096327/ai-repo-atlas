# TsinHzl/kiro2cc-proxy

⭐ 371 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/TsinHzl/kiro2cc-proxy) · 个人维护 · 中文 README

**把 Kiro 账号模型代理给 Claude Code / Codex CLI 的 Rust 代理服务**

将 Anthropic Claude API 格式请求转换为 Kiro API 请求的本地代理服务，使持有 Kiro 账号的用户能在 Claude Code、Codex CLI 及任意 OpenAI SDK 客户端中调用 Kiro 所支持的模型。提供 Anthropic 兼容端点与 OpenAI 兼容端点（/v1/chat/completions、/v1/responses），支持 SSE 流式、Token 自动刷新、多账号故障转移、负载均衡与智能重试，内置可选 Admin Web 管理面板。部署方式包括预编译包、源码构建、Docker Compose 与 systemd。README 注明国内使用需配置本地 HTTP/SOCKS5 代理。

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

- Anthropic API 与 OpenAI API 双兼容端点，可接入 Claude Code 与 Codex CLI
- 多账号支持：priority / balanced 两种负载均衡与自动故障转移
- Token 自动刷新、单请求最多 9 次智能重试
- 可选 Admin Web 管理面板：账号管理、Social/设备码登录、余额查询

## 适用场景

- 已有 Kiro 账号，想在 Claude Code 里使用其模型
- 团队用 Codex CLI 接入 OpenAI 兼容端点统一调用
- 多账号场景下按优先级或均衡分配请求并自动容错
- 在服务器上用 Docker 部署代理并通过管理面板维护账号

## 场景标签

`模型网关` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: **将 Anthropic Claude API 请求转换为 Kiro API 请求的 Rust 代理服务**
> L46: kiro2cc-proxy 是一个代理服务。它把标准的 Anthropic Claude API 请求转发给 Kiro（AWS 的 AI 编程工具），让你可以用 Claude Code使用Kiro账号的模型。
> L30: |**🧬 OpenAI 兼容 / Codex CLI**|提供 `/v1/chat/completions` 与 `/v1/responses` 端点，可直接接入 Codex CLI 及任意 OpenAI SDK 客户端|

## 星数曲线

```mermaid
xychart-beta
    title "TsinHzl/kiro2cc-proxy 星数(近 16 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 360 --> 377
    line [361, 365, 366, 367, 366, 369, 368, 370, 371, 374, 376, 369, 367, 368, 371, 371]
```

2026-11-25 361 → 2026-12-24 371（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `ac5f21564f06` · [字段定义](../../DATASET.md)*
