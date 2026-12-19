# Jacksunwei/agy-companion

⭐ 35 · Rust · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/Jacksunwei/agy-companion) · [官网](https://jacksunwei.github.io/agy-companion/) · 个人维护

**将已有 ChatGPT/Ollama Cloud/Gemini 订阅接入 Antigravity 模型选择器的本地代理**

用 Rust 编写的本地代理：运行单个静态可执行文件，绑定 127.0.0.1，使 Antigravity 原生模型选择器中可直接调用用户已有的 ChatGPT（OpenAI Codex）订阅、Ollama Cloud 账户与 Gemini API key。Gemini 请求原样转发以保留隐式提示缓存折扣，Codex 与 Ollama Cloud 请求经一跳翻译；附带侧边面板展示上下文窗口占用、缓存命中与按日/月成本统计。支持 macOS/Linux/Windows，经 npm/PyPI/GitHub Releases 分发，Apache-2.0 许可。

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

- 将 ChatGPT、Ollama Cloud、Gemini API 接入 Antigravity 原生模型选择器
- 单静态 Rust 可执行文件，运行时无需 Node/Python/Electron
- 实时上下文、提示缓存节省与按模型成本统计面板
- 仅绑定 127.0.0.1，凭据存本地 owner-only 文件，无中间云服务

## 适用场景

- 在 Antigravity 中直接调用已付费的 ChatGPT 或 Ollama Cloud 订阅模型
- 跟踪各模型的 token 用量与缓存节省，按日/月查看成本
- 在同一项目中切换内置模型与订阅模型，不离开编辑器

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A tiny, blazing-fast Rust proxy that plugs the AI subscriptions you already pay for into Antigravity.
> L34: Antigravity speaks the Gemini API. Antigravity Companion runs a local proxy that Antigravity points at: Gemini API 
> L27: - **Tiny and fast by construction** — One static Rust executable, with the entire side-panel UI compiled into the b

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `ab78ce1e3c1d` · [字段定义](../../DATASET.md)*
