# mnfst/llm-gateway

⭐ 7,726 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/mnfst/llm-gateway) · [官网](https://manifest.build) · 组织维护

**面向 AI 应用与 agent 的开源自托管 LLM 网关**

提供单一 OpenAI 兼容端点，将用户的 API key、订阅与本地模型统一接入并按策略路由（支持 "model": "auto" 自动选型）。附带全量请求日志、按 tag 的花费追踪与预算上限、失败时跨模型 fallback。通过 Docker 镜像自托管，或使用 $19/月 的云版本；支持 Railway/Render/AWS/GCP 等多平台一键部署，请求记录需持久化存储（PostgreSQL、S3 兼容存储或挂载卷）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容端点统一路由 700+ 模型、35 个内置 provider 连接与自定义端点
- 18 种订阅接入流（ChatGPT/Claude Max/Copilot 等）与 BYOK API key
- 全量成功/错误请求日志与按 tag 的花费追踪、预算上限与通知
- 查询失败时自动 fallback 到其他模型

## 适用场景

- 为多个 AI 应用/agent 提供统一模型接入端点，避免单一供应商锁定
- 追踪并限制团队或客户维度的 LLM 花费
- 将 ChatGPT/Claude 等订阅与 API key、本地模型混合使用

## 场景标签

`模型网关` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L30: Manifest LLM Gateway is an open-source LLM gateway for AI agents and apps. Connect your API keys, subscriptions, an
> L72: Manifest connects to **700+ models through 35 built-in provider connections** plus any custom OpenAI/Anthropic-comp

## 星数曲线

```mermaid
xychart-beta
    title "mnfst/llm-gateway 星数(近 25 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 7652 --> 7732
    line [7658, 7659, 7660, 7663, 7665, 7669, 7672, 7675, 7677, 7689, 7699, 7701, 7704, 7703, 7705, 7706, 7713, 7712, 7715, 7714, 7718, 7719, 7722, 7724, 7726]
```

2026-11-27 7,658 → 2026-12-26 7,726（+68）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `cb50de7dfb60` · [字段定义](../../DATASET.md)*
