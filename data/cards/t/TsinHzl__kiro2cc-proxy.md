# TsinHzl/kiro2cc-proxy

⭐ 373 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/TsinHzl/kiro2cc-proxy) · 个人维护 · 中文 README

**把 Kiro 账号模型代理给 Claude Code/Codex 使用的转换服务**

Rust 编写的代理服务，将 Anthropic Claude API 格式请求转发给 Kiro（AWS 的 AI 编程工具），并提供 OpenAI 兼容的 /v1/chat/completions 与 /v1/responses 端点供 Codex CLI 及 OpenAI SDK 客户端接入。支持 SSE 流式输出、function calling、extended thinking、Token 自动刷新、多账号负载均衡与故障转移。需持有 Kiro 账号并导出凭证；提供 macOS/Windows 预编译包、Docker Compose 镜像与源码构建三种部署方式，带可选 Web 管理面板。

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

- Anthropic API 兼容与 OpenAI 兼容双端点，可接入 Claude Code 与 Codex CLI
- 多账号优先级/均衡负载、单请求最多重试 9 次
- SSE 流式输出、tool use 与 extended thinking 支持
- 提供预编译包、GHCR Docker 镜像与 systemd 安装多种部署路径

## 适用场景

- 已有 Kiro 账号，想在 Claude Code 中调用其可用模型
- 用 OpenAI SDK 客户端或 Codex CLI 接入 Kiro 模型
- 团队需要多账号负载均衡与故障转移的代理网关
- 在服务器上用 Docker 部署带管理面板的 API 代理

## 场景标签

`模型网关` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: **将 Anthropic Claude API 请求转换为 Kiro API 请求的 Rust 代理服务**
> L27: |**🔌 Anthropic API 兼容**|完整支持 Anthropic Claude API 格式|
> L44: kiro2cc-proxy 是一个代理服务。它把标准的 Anthropic Claude API 请求转发给 Kiro（AWS 的 AI 编程工具），让你可以用 Claude Code使用Kiro账号的模型。

## 星数曲线

```mermaid
xychart-beta
    title "TsinHzl/kiro2cc-proxy 星数(近 16 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 365 --> 377
    line [366, 367, 366, 369, 368, 370, 371, 374, 376, 369, 367, 368, 371, 372, 373, 373]
```

2026-11-29 366 → 2026-12-28 373（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `45d4598f8130` · [字段定义](../../DATASET.md)*
