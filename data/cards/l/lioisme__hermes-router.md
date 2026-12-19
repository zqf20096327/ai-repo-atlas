# lioisme/hermes-router

⭐ 97 · Rust · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/lioisme/hermes-router) · [官网](https://hermesrouter.org) · 个人维护 · 中文 README

**自托管 OpenAI 兼容多供应商 AI 网关：单 Rust 二进制**

面向自托管运营者的 AI 网关，在多个上游供应商前提供统一的 OpenAI 兼容端点，附带钱包计费、按用户 API key、路由策略与嵌入式 Web 控制台。以单个 Rust 二进制交付（内置 rustls 与 SQLite），支持 Linux/Windows/macOS/Android（含 Magisk 模块）。关键机制：5 个第一方驱动加 18 个厂商驱动包、4 种入口协议适配、六种路由策略、凭证健康状态机、不可绕过的统一计费调用器。许可为 AGPL-3.0-only。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 OpenAI 兼容端点，支持 OpenAI/Anthropic Messages/Gemini 等四种入口协议
- 5 个第一方驱动 + 18 个厂商驱动包（含 Ollama、OpenRouter、Moonshot 等）
- 钱包计费、按用户 sk- key、六种路由策略与凭证健康状态机
- 单 Rust 二进制内置 SQLite 与 Vue 3 Web 控制台，五语言界面

## 适用场景

- 自托管统一网关接入多个 LLM 供应商
- 向团队或客户分发按用户计费的 API key
- 跨供应商配置模型路由、故障转移与成本策略

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: **A self-hosted, OpenAI-compatible multi-provider AI gateway — one Rust binary.**
> L54: - **5 first-party drivers** — anthropic, custom, deepseek, gemini and openai.

## 星数曲线

```mermaid
xychart-beta
    title "lioisme/hermes-router 星数(近 8 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 3 --> 105
    line [11, 18, 20, 22, 29, 33, 96, 97]
```

2026-12-12 11 → 2026-12-19 97（+86）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `46cc47d51361` · [字段定义](../../DATASET.md)*
