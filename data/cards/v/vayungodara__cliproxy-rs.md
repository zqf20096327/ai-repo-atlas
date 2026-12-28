# vayungodara/cliproxy-rs

⭐ 105 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/vayungodara/cliproxy-rs) · 个人维护

**为 Codex CLI 与 Claude Code 提供统一本地端点的 API 翻译与密钥故障转移代理**

用 Rust 重写的 CLIProxyAPI，读取相同的 config.yaml 与凭据格式，实现客户端路由与 v8 管理 API。核心机制：将 Codex CLI 的 Responses 请求与 Claude Code 的 Messages 请求翻译为各家 Chat Completions 格式；多个密钥与提供方挂在同一模型别名下，429 时冷却该密钥并切换到下一个。单个二进制内置仪表盘，可查看密钥流量、请求历史与工具设置。与 CLIProxyAPI v8.0.35 为部分对等（1,053/1,951 契约覆盖）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Responses/Messages/Chat Completions 三种格式间双向翻译
- 429 冷却与同别名密钥/提供方自动故障转移
- 单二进制内置仪表盘，兼容 CLIProxyAPI 配置与凭据文件
- 默认 soonest-reset 路由，支持 llama.cpp/Ollama/vLLM 本地模型

## 适用场景

- 让 Codex CLI 与 Claude Code 使用 DeepSeek/GLM/Kimi 等自己的 API key
- 多个密钥之间自动切换以应对限流
- 统一管理多个提供方的接入与请求监控
- 将编码代理指向本地 llama.cpp/Ollama/vLLM 服务

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L23: cliproxy-rs is a Rust rewrite of CLIProxyAPI. It reads the same `config.yaml` and credential formats and implements
> L25: - **API translation.** Codex CLI sends Responses requests, and the proxy sends Chat Completions to providers that o
> L130: Clients can send OpenAI (Chat Completions, Responses), Anthropic (Messages) or Gemini requests, and the proxy tran

## 星数曲线

```mermaid
xychart-beta
    title "vayungodara/cliproxy-rs 星数(近 21 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-28"]
    y-axis "stars" 80 --> 107
    line [82, 84, 86, 87, 88, 89, 91, 92, 91, 92, 93, 94, 96, 99, 100, 101, 102, 103, 104, 105, 105]
```

2026-11-29 82 → 2026-12-28 105（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `8e5c52fe95cf` · [字段定义](../../DATASET.md)*
