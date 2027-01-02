# lioisme/hermes-router

⭐ 458 · Rust · AGPL-3.0 · 推送 2026-12-28 · [GitHub](https://github.com/lioisme/hermes-router) · [官网](https://hermesrouter.org) · 个人维护 · 中文 README

**自托管多供应商 AI 网关，单一 Rust 二进制提供 OpenAI 兼容端点**

自托管网关，将多个 AI 供应商统一到单一 OpenAI 兼容端点之后：内置计量钱包计费、按用户 sk- 密钥、路由策略（ordered/weighted）与请求级故障转移。以单个 Rust 二进制交付，控制台（Vue 3）嵌入二进制，内置 SQLite，支持 Linux/Windows/macOS/Android，含 Magisk 模块。数据库须先手动 migrate 创建，服务器运行时不自动迁移。适用于需要统一接入、计费与管理多个上游模型供应商的运营者。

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

- 单二进制：Rust + rustls + 内置 SQLite，Linux 静态 musl 构建
- 5 个第一方驱动 + 17 个厂商驱动扩展包，4 种入口协议适配器
- 请求级计费：余额检查、路由、计量在同一短事务内提交
- 按用户密钥、钱包经济与可撤销会话管理

## 适用场景

- 为团队或平台统一多个模型供应商的 API 接入点
- 对模型调用做按用户计费与用量分析
- 在受控环境中自托管管理 LLM 流量与配额

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: **A self-hosted, OpenAI-compatible multi-provider AI gateway — one Rust binary.**
> L24: AI providers ship incompatible APIs, quotas and billing models. Hermes Router puts
> L56: - **5 first-party drivers** — anthropic, custom, deepseek, gemini and openai.

## 星数曲线

```mermaid
xychart-beta
    title "lioisme/hermes-router 星数(近 21 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 502
    line [11, 18, 20, 22, 29, 33, 96, 97, 101, 110, 118, 121, 172, 209, 252, 293, 330, 404, 435, 458, 458]
```

2026-12-12 11 → 2027-01-02 458（+447）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `cb32aa567967` · [字段定义](../../DATASET.md)*
