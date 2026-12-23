# Jacksunwei/agy-companion

⭐ 44 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/Jacksunwei/agy-companion) · [官网](https://jacksunwei.github.io/agy-companion/) · 个人维护

**把第三方模型订阅接入 Google Antigravity 模型选择器的本地插件**

Rust 实现的 Google Antigravity 插件，以本地 sidecar 进程运行在 loopback 上：将 ChatGPT (Codex)、Ollama Cloud、本地 Ollama、OpenRouter、OpenCode Go、Gemini API 等第三方模型接入 Antigravity 原生模型选择器。Gemini 流量原样转发，其他提供商的请求经一次翻译转换；同一数据流驱动侧边面板，实时显示上下文占用、prompt 缓存命中与费用统计。凭据存于本地 owner-only 文件，无中间云服务。预编译二进制经 npm/PyPI/GitHub Releases 分发，覆盖 macOS/Linux/Windows。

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

- 在 Antigravity 原生模型选择器中并排显示内置与第三方模型
- 实时 Monitor/Usage 面板：上下文占用、缓存命中率、按模型/提供商的费用分解
- 本地 sidecar 仅绑定 127.0.0.1，请求直连配置的提供商，凭据存本地
- 单个静态 Rust 可执行文件，运行时无需 Node/Python/Electron

## 适用场景

- 在 Antigravity 中直接使用已有的 ChatGPT/Ollama/OpenRouter 订阅而无需切换工具
- 跟踪多模型编码会话的 token 消耗与每日/每月费用
- 用本地 Ollama 模型配合 Antigravity 编码流程

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A tiny, Rust-implemented Google Antigravity (<code>agy</code>) plugin for third-party AI subscriptions and BYOM/BYO
> L62: Antigravity speaks the Gemini API. Antigravity Companion runs as a local Antigravity plugin sidecar on loopback: Ge
> L53: - **One model picker for every subscription** — Your **ChatGPT** plan, **Ollama Cloud** account, local **Ollama** m

## 星数曲线

```mermaid
xychart-beta
    title "Jacksunwei/agy-companion 星数(近 14 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 3 --> 47
    line [6, 10, 11, 15, 17, 22, 30, 31, 33, 34, 35, 40, 44, 44]
```

2026-12-04 6 → 2026-12-23 44（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `74ac7d50de82` · [字段定义](../../DATASET.md)*
