# Jacksunwei/agy-companion

⭐ 35 · Rust · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/Jacksunwei/agy-companion) · [官网](https://jacksunwei.github.io/agy-companion/) · 个人维护 · 中文 README

**把第三方模型订阅接入 Google Antigravity 模型选择器的本地插件**

一个 Rust 实现的 Google Antigravity 插件，以本地 sidecar 运行在 127.0.0.1 回环端口：将 ChatGPT (Codex)、Ollama Cloud、本地 Ollama、OpenRouter、OpenCode Go、Gemini API 等账号接入 Antigravity 原生模型选择器。Gemini 流量原样转发以保留隐式提示缓存折扣，其余请求经一跳翻译。附带 Monitor/Usage/Settings 面板，展示上下文占用、缓存命中率与逐模型/逐 provider 的成本统计，凭据存于本地 owner-only 文件。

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

- 单静态 Rust 可执行文件，运行时无需 Node/Python/Electron
- Gemini API 流量原样转发以保留提示缓存折扣
- 实时面板跟踪上下文占用、缓存命中与 7 天成本
- 本地 Ollama 模型动态发现，支持 num_ctx 覆盖与思考控制

## 适用场景

- 在 Antigravity 编辑器内直接切换各订阅账号下的模型
- 跟踪各模型/provider 的 token 用量与月度花费
- 本地连 Ollama 模型并零成本计入用量统计

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A tiny, Rust-implemented Google Antigravity (<code>agy</code>) plugin for third-party AI subscriptions and BYOM/BYO
> L61: Antigravity speaks the Gemini API. Antigravity Companion runs as a local Antigravity plugin sidecar on loopback: Ge

## 星数曲线

```mermaid
xychart-beta
    title "Jacksunwei/agy-companion 星数(近 12 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 4 --> 37
    line [6, 10, 11, 15, 17, 22, 30, 31, 33, 34, 35, 35]
```

2026-12-04 6 → 2026-12-20 35（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `d443967a1cdf` · [字段定义](../../DATASET.md)*
