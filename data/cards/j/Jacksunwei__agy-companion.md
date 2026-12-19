# Jacksunwei/agy-companion

⭐ 35 · Rust · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/Jacksunwei/agy-companion) · [官网](https://jacksunwei.github.io/agy-companion/) · 个人维护 · 中文 README

**把第三方模型订阅接入 Google Antigravity 模型选择器的本地插件**

Rust 编写的 Google Antigravity 插件：将 ChatGPT (Codex)、Ollama Cloud、本地 Ollama、OpenRouter、OpenCode Go、Gemini API 等已有订阅/密钥接入 Antigravity 原生模型选择器。以本地 sidecar 进程运行，仅绑定 127.0.0.1；Gemini API 流量原样透传，其余请求经一跳转换，并统计上下文占用、prompt cache 命中与逐模型成本。单个静态可执行文件，提供 Monitor/Usage/Settings 侧面板。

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

- 单静态 Rust 可执行文件，运行时无 Node/Python/Electron 依赖
- 本地 loopback sidecar，请求直达提供商，凭证存于本地 owner-only 文件
- 实时上下文占用、prompt cache 命中率与 7 天 token/成本图表
- 本地 Ollama 模型自动发现，支持 thinking 控制与 num_ctx 覆盖

## 适用场景

- 在 Antigravity 编辑器内切换多个已有的模型订阅
- 追踪各模型 token 消耗与费用
- 用本地 Ollama 模型配合 Antigravity 编码

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A tiny, Rust-implemented Google Antigravity (<code>agy</code>) plugin for third-party AI subscriptions and BYOM/BYO
> L61: Antigravity speaks the Gemini API. Antigravity Companion runs as a local Antigravity plugin sidecar on loopback: Ge
> L53: - **One model picker for every subscription** — Your **ChatGPT** plan, **Ollama Cloud** account, local **Ollama** m

## 星数曲线

```mermaid
xychart-beta
    title "Jacksunwei/agy-companion 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 4 --> 37
    line [6, 10, 11, 15, 17, 22, 30, 31, 33, 34, 35]
```

2026-12-04 6 → 2026-12-19 35（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8195112c9f7d` · [字段定义](../../DATASET.md)*
