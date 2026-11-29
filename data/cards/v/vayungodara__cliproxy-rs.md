# vayungodara/cliproxy-rs

⭐ 82 · Rust · MIT · 推送 2026-11-27 · [GitHub](https://github.com/vayungodara/cliproxy-rs) · 个人维护

**本地代理端点：让 Codex CLI 与 Claude Code 使用 DeepSeek/GLM/Kimi 等 API**

用 Rust 重写的 CLIProxyAPI：在本地启动单一 HTTP 端点，将 Codex CLI 的 Responses 请求与 Claude Code 的 Messages 请求翻译为各提供商的 Chat Completions 等格式，并在多密钥间做 429 冷却与故障转移。读取 CLIProxyAPI 的 config.yaml 与凭据文件，实现 v8.0.35 的部分契约。内置仪表盘展示密钥流量、请求历史与工具设置；单一二进制，含 CLI 与 AI-SETUP.md 供编码 agent 自动安装。对 CLIProxyAPI 的覆盖为部分（1,053/1,951 契约）。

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

- Responses/Messages/Chat Completions 三种格式间的 API 请求翻译
- 多密钥故障转移：429 冷却后切换同别名下的其他密钥或提供商
- 单一 Rust 二进制内置仪表盘，读取 CLIProxyAPI 的 config.yaml 与凭据
- 支持 llama.cpp/Ollama/vLLM 等本地模型作为上游

## 适用场景

- 在 Codex CLI 中使用 DeepSeek/GLM/Kimi 等 API key
- 让 Claude Code 通过本地端点调用非 Anthropic 模型
- 管理多个提供商密钥并在限流时自动切换
- 把本地 llama.cpp/Ollama/vLLM 模型接入编码 agent

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L23: cliproxy-rs is a Rust rewrite of CLIProxyAPI. It reads the same `config.yaml` and credential formats and implements
> L25: - **API translation.** Codex CLI sends Responses requests, and the proxy sends Chat Completions to providers that o
> L119: |Any OpenAI Chat Completions-compatible API: DeepSeek, GLM (Z.ai), Kimi (Moonshot), OpenRouter, OpenCode Go, your 

## 星数曲线

```mermaid
xychart-beta
    title "vayungodara/cliproxy-rs 星数(近 18 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-26", "2026-11-28", "2026-11-29"]
    y-axis "stars" 43 --> 85
    line [46, 47, 48, 49, 50, 51, 46, 67, 70, 71, 72, 73, 75, 77, 78, 80, 82, 82]
```

2026-10-27 46 → 2026-11-29 82（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `49e73e0a32df` · [字段定义](../../DATASET.md)*
