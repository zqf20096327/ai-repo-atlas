# Jacksunwei/agy-companion

⭐ 100 · Rust · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/Jacksunwei/agy-companion) · [官网](https://jacksunwei.github.io/agy-companion/) · 个人维护

**把自有 ChatGPT/Ollama 等订阅接入 Google Antigravity 模型选择器的本地插件**

本地 Rust 编写的 Google Antigravity 插件，将用户已有的 ChatGPT (Codex)、Ollama Cloud、Local Ollama、OpenRouter、OpenCode Go、Gemini API 账户接入 Antigravity 原生模型选择器。提供 /lead-worker 技能与 provider_status MCP 在派发 Worker 会话前检查实时配额，并本地记录上下文填充、prompt-cache 命中率、用量与名义成本（SQLite 存储 7d/30d）。sidecar 仅绑定 127.0.0.1，不保留 prompt/回复文本。预编译二进制经 npm/PyPI/GitHub Releases 发布，覆盖 macOS/Linux/Windows。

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

- 一个静态原生可执行文件，通过 npx 一条命令安装
- 接入 6 类外部模型来源并显示实时配额/余额/限额
- 本地记录 token、cache 命中率与名义成本，按 Provider/Project/Model 细分
- 本地 Ollama 路径全程 127.0.0.1 且零内容保留

## 适用场景

- 在 Antigravity 中复用已有的 ChatGPT/Gemini API 订阅选模型
- 派发并行编码任务前检查各提供商实时配额
- 统计各模型/项目的 token 用量与缓存节省成本

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A lightweight, local Rust plugin that makes Google Antigravity (<code>agy</code>) go further — more models, longer 
> L6:  Use your existing ChatGPT (OpenAI Codex) plan, Ollama Cloud , Local Ollama , OpenRouter , OpenCode Go , and Gemini 
> L63: - **Brings subscriptions *in*, never extracts Antigravity *out*** — Routes your own accounts (ChatGPT, Ollama, Open

## 星数曲线

```mermaid
xychart-beta
    title "Jacksunwei/agy-companion 星数(近 19 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 0 --> 109
    line [6, 10, 11, 15, 17, 22, 30, 31, 33, 34, 35, 40, 44, 47, 62, 66, 71, 77, 100]
```

2026-12-04 6 → 2026-12-30 100（+94）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `700d0f3cdd1f` · [字段定义](../../DATASET.md)*
