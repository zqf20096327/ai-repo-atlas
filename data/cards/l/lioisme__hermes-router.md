# lioisme/hermes-router

⭐ 252 · Rust · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/lioisme/hermes-router) · [官网](https://hermesrouter.org) · 个人维护 · 中文 README

**自托管 OpenAI 兼容的多供应商 AI 网关（单 Rust 二进制）**

以一个 Rust 二进制交付的自托管 AI 网关：对外提供统一的 OpenAI 兼容端点，将请求路由到多个上游供应商，并内置计量钱包计费、按用户密钥、路由策略与嵌入式 Web 控制台（Vue 3，多语言）。支持 5 个第一方驱动与可扩展的 17 厂商驱动包，提供请求级故障转移、SOCKS5/vless 出口代理、/metrics 与结构化日志。数据库需先执行一次 migrate 命令创建，服务器运行时不自动迁移。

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

- 单 Rust 二进制，控制台嵌入式交付，Linux 为静态 musl 构建
- 统一 OpenAI 兼容入口 + 4 种入口协议适配（OpenAI Chat/Responses、Anthropic Messages、Gemini）
- 请求级计费事务：余额检查、路由、计量、配额一次性提交
- ordered/weighted 路由策略与凭证轮换调度、请求内故障转移

## 适用场景

- 自托管统一管理多个 LLM 供应商的 API 接入
- 为团队/用户分发按额度计费的 API 密钥与钱包
- 在多个上游凭证与模型间配置路由与故障转移

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: **A self-hosted, OpenAI-compatible multi-provider AI gateway — one Rust binary.**
> L24: AI providers ship incompatible APIs, quotas and billing models. Hermes Router puts
> L26: per-user keys, routing policies and a web console — while shipping as a **single

## 星数曲线

```mermaid
xychart-beta
    title "lioisme/hermes-router 星数(近 15 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 0 --> 276
    line [11, 18, 20, 22, 29, 33, 96, 97, 101, 110, 118, 121, 172, 209, 252]
```

2026-12-12 11 → 2026-12-26 252（+241）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `a9b641e7ea2d` · [字段定义](../../DATASET.md)*
