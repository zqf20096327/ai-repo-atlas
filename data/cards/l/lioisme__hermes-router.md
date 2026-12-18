# lioisme/hermes-router

⭐ 96 · Rust · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/lioisme/hermes-router) · [官网](https://hermesrouter.org) · 个人维护 · 中文 README

**自托管 OpenAI 兼容的多提供商 AI 网关，单一 Rust 二进制**

以单一 Rust 二进制形式提供的自托管 AI 网关：在多个上游提供商前暴露一个 OpenAI 兼容端点，内置计量钱包计费、按用户 API 密钥、路由策略（优先级权重/轮询/故障转移等 6 种）与嵌入的 Vue 3 Web 控制台。提供 12 个第一方驱动和 4 种入口协议适配器（OpenAI Chat/Responses、Anthropic Messages、Gemini），未知参数透明转发。支持 Docker、8 平台预编译二进制、Android Magisk 模块与源码构建。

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

- 单一 Rust 二进制，内嵌 SQLite 与 Web 控制台，Linux 静态 musl 构建
- 12 个第一方驱动 + 4 种入口协议适配器（OpenAI/Anthropic/Gemini）
- 6 种路由策略与每凭证健康状态管理（active/cooling/disabled）
- 钱包计费、按用户 sk- 密钥、用量分析与强制计费调用链

## 适用场景

- 将多个 LLM 提供商统一为一个 OpenAI 兼容端点供应用调用
- 对内分发按用户计费和额度管理的 API 密钥
- 在 Linux/Windows/macOS/Android 设备上自托管网关服务

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: **A self-hosted, OpenAI-compatible multi-provider AI gateway — one Rust binary.**
> L24: AI providers ship incompatible APIs, quotas and billing models. Hermes Router puts
> L26: per-user keys, routing policies and a web console — while shipping as a **single

## 星数曲线

```mermaid
xychart-beta
    title "lioisme/hermes-router 星数(近 7 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 3 --> 104
    line [11, 18, 20, 22, 29, 33, 96]
```

2026-12-12 11 → 2026-12-18 96（+85）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `eca532d18340` · [字段定义](../../DATASET.md)*
