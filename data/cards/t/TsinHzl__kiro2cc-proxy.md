# TsinHzl/kiro2cc-proxy

⭐ 372 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/TsinHzl/kiro2cc-proxy) · 个人维护 · 中文 README

**将 Anthropic API 请求转换为 Kiro API 的 Rust 代理服务**

Rust 编写的代理服务，接收标准 Anthropic Claude API 格式请求并转发给 Kiro（AWS 的 AI 编程工具），使 Claude Code / Codex CLI 等客户端可以使用 Kiro 账号中的模型。提供 /v1/messages 与 /v1/chat/completions、/v1/responses 端点，支持 SSE 流式输出、function calling、extended thinking、多账号故障转移、负载均衡与 Token 自动刷新。使用前提为 Kiro 账号；README 声明国内网络环境必须配置本地 HTTP/SOCKS5 代理。提供预编译包、Docker 镜像、源码构建三种部署方式，并带可选 Admin Web 管理面板。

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

- Anthropic API 与 OpenAI API 双格式端点，可接入 Claude Code 与 Codex CLI
- 多账号优先级/均衡两种负载均衡模式，单请求最多重试 9 次
- 支持 SSE 流式、function calling、extended thinking 与 WebSearch 工具转换
- 可选 Admin Web 面板：账号管理、余额查询、API Key 创建

## 适用场景

- 在 Claude Code 中使用 Kiro 账号内的模型
- 为团队部署带多账号故障转移的 API 代理服务
- 通过管理面板集中管理多个 Kiro 账号与 API Key

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: **将 Anthropic Claude API 请求转换为 Kiro API 请求的 Rust 代理服务**
> L44: kiro2cc-proxy 是一个代理服务。它把标准的 Anthropic Claude API 请求转发给 Kiro（AWS 的 AI 编程工具），让你可以用 Claude Code使用Kiro账号的模型。

## 星数曲线

```mermaid
xychart-beta
    title "TsinHzl/kiro2cc-proxy 星数(近 15 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-26"]
    y-axis "stars" 364 --> 377
    line [365, 366, 367, 366, 369, 368, 370, 371, 374, 376, 369, 367, 368, 371, 372]
```

2026-11-27 365 → 2026-12-26 372（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `99ebd254675f` · [字段定义](../../DATASET.md)*
