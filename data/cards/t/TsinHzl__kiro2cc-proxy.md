# TsinHzl/kiro2cc-proxy

⭐ 369 · Rust · MIT · 推送 2026-12-18 · [GitHub](https://github.com/TsinHzl/kiro2cc-proxy) · 个人维护 · 中文 README

**把 Kiro 账号模型代理给 Claude Code/Codex 使用的 Rust 代理服务**

将标准 Anthropic Claude API 请求转换为 Kiro API 请求的本地/服务器代理：把登录的 Kiro 账号模型接入 Claude Code、Codex CLI 及任意 OpenAI SDK 客户端。提供 Anthropic 与 OpenAI 兼容端点、SSE 流式输出、工具调用、extended thinking、WebSearch 工具转换；支持多账号优先级故障转移与负载均衡、OAuth Token 自动刷新、账号级 HTTP/SOCKS5 代理。需要已有 Kiro 账号；README 声明国内访问 Claude 模型须配置本地代理，且项目仅供研究使用。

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
- 多账号优先级故障转移与 balanced/priority 负载均衡
- OAuth Token 自动刷新，账号级 HTTP/SOCKS5 代理
- 可选 Web Admin 面板：账号管理、余额查询、API Key 创建

## 适用场景

- 让 Claude Code 走 Kiro 账号的模型额度
- 把 Codex CLI 或 OpenAI SDK 客户端接到 Kiro 支持的模型上
- 多账号场景下做故障转移与负载分配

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
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-19"]
    y-axis "stars" 356 --> 377
    line [357, 358, 360, 361, 365, 366, 367, 366, 369, 368, 370, 371, 374, 376, 369, 369]
```

2026-11-20 357 → 2026-12-19 369（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `fb4781dfb0d9` · [字段定义](../../DATASET.md)*
