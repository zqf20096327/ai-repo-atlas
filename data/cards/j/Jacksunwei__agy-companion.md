# Jacksunwei/agy-companion

⭐ 66 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/Jacksunwei/agy-companion) · [官网](https://jacksunwei.github.io/agy-companion/) · 个人维护 · 中文 README

**把第三方模型订阅接入 Antigravity 模型选择器的本地插件**

Rust 编写的 Google Antigravity 插件（sidecar），将 ChatGPT (Codex)、Ollama Cloud/本地 Ollama、OpenRouter、OpenCode Go、Gemini API 等已有订阅接入 Antigravity 原生模型选择器。本地回环端口运行，请求直连所配置的提供商；侧面板提供实时上下文占用、prompt 缓存命中与用量/成本统计，内置 /lead-worker 技能做 Lead-Worker 会话配对。预编译二进制经 npm/PyPI/GitHub Releases 分发，支持 macOS/Linux/Windows。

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

- 一个模型选择器内切换多个订阅（Codex/Ollama/OpenRouter/OpenCode Go/Gemini API/本地 Ollama）
- 实时 Monitor/Usage 面板：上下文占用、缓存命中、按模型/提供商的成本分解
- 单一静态 Rust 可执行文件，运行时无需 Node/Python/Electron
- 本地回环直连提供商，凭据存于本地 owner-only 文件

## 适用场景

- 在 Antigravity 中混用已有 ChatGPT/Gemini/OpenRouter 订阅而不切换编辑器
- 监控编码会话的 token 用量与每日/每月花费
- 用本地 Ollama 模型零成本配合 Antigravity 工作

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A tiny, Rust-implemented Google Antigravity (<code>agy</code>) plugin for third-party AI subscriptions and BYOM/BYO
> L62: Antigravity speaks the Gemini API. Antigravity Companion runs as a local Antigravity plugin sidecar on loopback: Ge

## 星数曲线

```mermaid
xychart-beta
    title "Jacksunwei/agy-companion 星数(近 16 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 0 --> 72
    line [6, 10, 11, 15, 17, 22, 30, 31, 33, 34, 35, 40, 44, 47, 62, 66]
```

2026-12-04 6 → 2026-12-26 66（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `7bc175041e49` · [字段定义](../../DATASET.md)*
