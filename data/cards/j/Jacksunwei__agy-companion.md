# Jacksunwei/agy-companion

⭐ 71 · Rust · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/Jacksunwei/agy-companion) · [官网](https://jacksunwei.github.io/agy-companion/) · 个人维护 · 中文 README

**为 Google Antigravity 模型选择器接入第三方 AI 订阅与密钥**

以 Rust 编写的 Antigravity 本地插件：运行于 loopback 的 sidecar，将 ChatGPT (Codex)、Ollama Cloud/本地 Ollama、OpenRouter、OpenCode Go、Gemini API 等第三方订阅与密钥接入 Antigravity 原生模型选择器。Gemini 流量经确定性规范化保留隐式提示缓存；面板提供上下文占用、缓存命中与按模型/按天成本监控。请求从本机直连所配置的服务商，凭据存于本地 owner-only 文件，发布为单静态可执行文件，无需 Node/Python 运行时。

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

- 将 6 类订阅/密钥接入 Antigravity 原生模型选择器并支持中途切换
- 侧边面板实时显示上下文占用、prompt-cache 命中率与 7 天成本/缓存节省
- 本地 loopback sidecar 直连服务商，凭据保留在本地 owner-only 文件
- 提供 /lead-worker 技能与只读 MCP server（provider_status）读取配额状态

## 适用场景

- 在 Antigravity 编辑器内直接切换已有的 ChatGPT/Ollama/OpenRouter 订阅模型
- 监控内置与第三方模型的 token 用量与每日/每月花费
- 用本地 Ollama 模型配合零成本追踪进行编码
- Lead/Worker 分工前检查各服务商配额与冷却窗口

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A tiny, Rust-implemented Google Antigravity (<code>agy</code>) plugin for third-party AI subscriptions and BYOM/BYO
> L6:  Connect your existing ChatGPT (OpenAI Codex) plan, Ollama Cloud account, OpenRouter key, OpenCode Go subscription, 
> L62: Antigravity speaks the Gemini API. Antigravity Companion runs as a local Antigravity plugin sidecar on loopback: Ge

## 星数曲线

```mermaid
xychart-beta
    title "Jacksunwei/agy-companion 星数(近 17 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 0 --> 77
    line [6, 10, 11, 15, 17, 22, 30, 31, 33, 34, 35, 40, 44, 47, 62, 66, 71]
```

2026-12-04 6 → 2026-12-27 71（+65）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `3391a39ef10d` · [字段定义](../../DATASET.md)*
