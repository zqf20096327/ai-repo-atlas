# Jacksunwei/agy-companion

⭐ 106 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/Jacksunwei/agy-companion) · [官网](https://jacksunwei.github.io/agy-companion/) · 个人维护

**为 Google Antigravity 接入自有模型账号的本地插件，附用量与成本跟踪**

本地 Rust 插件，向 Google Antigravity 原生模型选择器注入用户自有账号：ChatGPT Codex（浏览器 OAuth 一键登录）、OpenCode Go、Ollama Cloud、OpenRouter、Gemini API 与本地 Ollama 守护进程，并提供 /lead-worker 技能与 provider_status MCP 做配额检查、并行 Worker 派发。本地记录 token、缓存命中率与名义成本（SQLite，7d/30d），不保留 prompt/补全文本。经 npx/uvx 安装预编译二进制，单静态可执行文件，支持 macOS/Linux/Windows。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将自有订阅账号注入 Antigravity 原生模型选择器，单向设计不外泄内置模型
- /lead-worker 技能与 provider_status MCP 做实时配额检查与并行任务派发
- 本地 SQLite 记录 token、prompt-cache 命中率与名义成本，7d/30d 分解
- 本地 sidecar 仅绑定 127.0.0.1，凭证存 0600 文件

## 适用场景

- 在 Antigravity 中直接使用已有的 ChatGPT/OpenRouter 订阅额度
- 接入本地 Ollama 模型并追踪用量
- 派发编码任务前先检查各 provider 剩余额度

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  A lightweight, local Rust plugin that makes Google Antigravity (<code>agy</code>) go further — more models, longer 
> L63: - **Brings subscriptions *in*, never extracts Antigravity *out*** — Routes your own accounts (ChatGPT, Ollama, Open
> L100: 3. **Connect a provider** — Sign in with **ChatGPT** or paste an API key for **OpenCode Go**, **Ollama Cloud**, **

## 星数曲线

```mermaid
xychart-beta
    title "Jacksunwei/agy-companion 星数(近 20 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 0 --> 116
    line [6, 10, 11, 15, 17, 22, 30, 31, 33, 34, 35, 40, 44, 47, 62, 66, 71, 77, 100, 106]
```

2026-12-04 6 → 2026-12-31 106（+100）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `05ddd5a8d049` · [字段定义](../../DATASET.md)*
