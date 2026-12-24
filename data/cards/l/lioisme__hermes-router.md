# lioisme/hermes-router

⭐ 209 · Rust · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/lioisme/hermes-router) · [官网](https://hermesrouter.org) · 个人维护 · 中文 README

**自托管 OpenAI 兼容多供应商 AI 网关（单 Rust 二进制）**

自托管的 AI 网关，将多个上游供应商统一到单个 OpenAI 兼容端点之后，内置计量钱包计费、按用户的 sk-… 密钥、六种路由策略与凭据健康状态管理，并嵌入 Vue 3 Web 控制台。以单个 Rust 二进制交付（Linux 为静态 musl 构建），数据存于捆绑的 SQLite，支持 Linux/Windows/macOS/Android（含 Magisk 模块）。注意 AGPL-3.0-only 许可，且与同名 Hermes Agent 项目无关。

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

- 单二进制内嵌控制台与 SQLite，四平台八构建目标
- 5 个第一方驱动 + hermes-driver 扩展包新增 17 个供应商驱动
- 6 种路由策略与凭据四态健康管理（重启后保留）
- 钱包计费统一走不可绕过的调用器，含缓存 token 计量

## 适用场景

- 自托管统一管理多个 AI 供应商密钥与配额
- 给团队/用户分发按用户的 API 密钥并计量计费
- 多上游模型间做故障转移与按成本路由
- 在 Android 设备上通过 Magisk 模块运行网关

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L24: AI providers ship incompatible APIs, quotas and billing models. Hermes Router puts
> L54: - **5 first-party drivers** — anthropic, custom, deepseek, gemini and openai.
> L26: per-user keys, routing policies and a web console — while shipping as a **single

## 星数曲线

```mermaid
xychart-beta
    title "lioisme/hermes-router 星数(近 13 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 0 --> 188
    line [11, 18, 20, 22, 29, 33, 96, 97, 101, 110, 118, 121, 172]
```

2026-12-12 11 → 2026-12-24 172（+161）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8a48f7f87a43` · [字段定义](../../DATASET.md)*
