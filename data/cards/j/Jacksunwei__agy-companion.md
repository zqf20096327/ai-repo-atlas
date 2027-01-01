# Jacksunwei/agy-companion

⭐ 110 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/Jacksunwei/agy-companion) · [官网](https://jacksunwei.github.io/agy-companion/) · 个人维护 · 中文 README

**为 Google Antigravity 接入自有模型账号的本地插件，含配额与成本追踪**

本地 Rust 插件，将用户已有的 ChatGPT (OpenAI Codex)、Ollama Cloud、Local Ollama、OpenRouter、OpenCode Go 与 Gemini API 账号接入 Google Antigravity 原生模型选择器。提供 /lead-worker 技能与 provider_status MCP 做派发前配额检查，实时追踪上下文占用、prompt-cache 命中率、token 量与名义成本（本地 SQLite 存储 7/30 天历史）。以单一静态可执行文件分发，覆盖 macOS/Linux/Windows，凭据存于本机 0600 权限文件，不保留 prompt 与响应文本。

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

- 将多类外部模型账号接入 Antigravity 原生模型选择器
- 实时配额、token、缓存命中与名义成本追踪（本地 SQLite）
- /lead-worker 技能支持派发前配额检查与并行 Worker 会话
- 本地 sidecar 仅绑定 127.0.0.1，零内容留存

## 适用场景

- 在 Antigravity 中复用已有的 ChatGPT 或 Gemini 订阅额度
- 通过 agyc 命令行或 Web UI 选择已接入的模型
- 派发编码任务前检查各 provider 实时配额
- 追踪各 provider/项目/模型的 token 用量与成本

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A lightweight, local Rust plugin that makes Google Antigravity (<code>agy</code>) go further — more models, longer 
> L104: - **Strictly validated Antigravity plugin** — Passes `agy plugin validate --strict` and integrates cleanly through
> L142: 3. **Connect a provider** — Sign in with **ChatGPT** or paste an API key for **OpenCode Go**, **Ollama Cloud**, **

## 星数曲线

```mermaid
xychart-beta
    title "Jacksunwei/agy-companion 星数(近 21 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 0 --> 120
    line [6, 10, 11, 15, 17, 22, 30, 31, 33, 34, 35, 40, 44, 47, 62, 66, 71, 77, 100, 106, 110]
```

2026-12-04 6 → 2027-01-01 110（+104）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `37994ab22817` · [字段定义](../../DATASET.md)*
