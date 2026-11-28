# Noveum/ai-gateway

⭐ 100 · Rust · Apache-2.0 · 推送 2026-11-24 · [GitHub](https://github.com/Noveum/ai-gateway) · [官网](https://noveum.ai) · 组织维护

**Rust 编写的多供应商 OpenAI 兼容 AI 网关**

以 Rust 编写的 OpenAI 兼容多供应商 AI 网关，对外暴露统一的 Chat Completions 接口，通过 x-provider 请求头切换上游（默认 OpenAI）。支持流式与缓冲响应、供应商间格式转换（Anthropic Messages、Bedrock Converse 到 OpenAI 形态）、带 token/缓存/长上下文计费的定价目录，以及本地或平台托管的 Nova Guard 策略（正则、PII、密钥、schema、token 限额）。提供原生二进制、Docker、Rust 库、Cloudflare Worker 四种部署形态；网关本身不存储供应商凭证，凭据按请求提供。要求 Rust 1.94.1 以上。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 OpenAI Chat Completions 接口，x-provider 头切换上游，缺省为 OpenAI
- Anthropic Messages 与 Bedrock Converse 到 OpenAI 的流式转换
- 带 token、缓存、长上下文、工具费的版本化定价目录
- Nova Guard 策略：本地无状态或平台托管，覆盖正则/PII/密钥/限额

## 适用场景

- 用一个统一接口接入多家模型供应商并按请求切换
- 对 AI 调用做成本核算与费用上限控制
- 在网关层执行 PII、密钥、allowlist 等 guardrail 策略

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: An OpenAI-compatible, multi-provider AI gateway written in Rust, with streaming,
> L19: The gateway exposes one OpenAI Chat Completions surface. Select an upstream with
> L31: - native binary, Docker, Rust library, and Cloudflare Worker deployment shapes.

## 星数曲线

```mermaid
xychart-beta
    title "Noveum/ai-gateway 星数(近 6 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-11-06", "2026-11-08", "2026-11-20", "2026-11-28"]
    y-axis "stars" 96 --> 101
    line [97, 98, 97, 99, 100, 100]
```

2026-10-26 97 → 2026-11-28 100（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `2abf358c779a` · [字段定义](../../DATASET.md)*
