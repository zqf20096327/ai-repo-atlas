# TsinHzl/kiro2cc-proxy

⭐ 371 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/TsinHzl/kiro2cc-proxy) · 个人维护 · 中文 README

**把 Kiro 账号模型代理到 Claude Code 与 Codex CLI 的代理服务**

用 Rust 编写的本地/服务器代理服务，将 Anthropic Claude API 格式请求转发给 Kiro（AWS 的 AI 编程工具），并提供 OpenAI 兼容的 /v1/chat/completions 与 /v1/responses 端点供 Codex CLI 等客户端接入。功能包括 SSE 流式响应、Token 自动刷新、多账号故障转移、负载均衡（priority/balanced）、智能重试、extended thinking、function calling、内置 WebSearch 转换，以及可选的 Admin Web 管理面板和账号级 HTTP/SOCKS5 代理。使用前提是拥有 Kiro 账号；国内用户需配置本地代理否则请求返回 INVALID_MODEL_ID。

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
- 多账号支持，按优先级自动故障转移，负载均衡两种模式
- Token 自动刷新、单请求最多重试 9 次的智能重试机制
- 可选 Admin Web 管理面板：账号管理、Social/设备码登录、KAM 批量导入

## 适用场景

- 用 Claude Code 客户端调用 Kiro 账号上可用的模型
- 让 OpenAI SDK 客户端或 Codex CLI 通过兼容端点访问模型
- 团队部署时对多个 Kiro 账号做负载均衡与故障转移

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: **将 Anthropic Claude API 请求转换为 Kiro API 请求的 Rust 代理服务**
> L29: |**🔌 Anthropic API 兼容**|完整支持 Anthropic Claude API 格式|
> L30: |**🧬 OpenAI 兼容 / Codex CLI**|提供 `/v1/chat/completions` 与 `/v1/responses` 端点，可直接接入 Codex CLI 及任意 OpenAI SDK 客户端|

## 星数曲线

```mermaid
xychart-beta
    title "TsinHzl/kiro2cc-proxy 星数(近 15 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 360 --> 377
    line [361, 365, 366, 367, 366, 369, 368, 370, 371, 374, 376, 369, 367, 368, 371]
```

2026-11-24 361 → 2026-12-23 371（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `97dd9aeddaa0` · [字段定义](../../DATASET.md)*
