# praxis-proxy/ai

⭐ 61 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/praxis-proxy/ai) · 组织维护

**面向 AI 代理流量的策略网关：协议转换、路由与治理**

基于 Praxis 代理运行时构建的 AI 网关，将感知服务商的路由、协议转换、有状态 OpenAI API 与代理流量收进可配置代理。客户端保持原有 API 形态，网关负责按请求内容（API 格式、模型、MCP 工具名）选择后端并施加策略，包括凭据注入、提示词增强、外部 guardrails、令牌限额与计量。以 Rust 编写，提供 ghcr 容器镜像与源码构建两种方式；README 标注当前为 alpha 软件，v1.0.0 前接口与配置可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 按 API 格式、模型或 MCP 工具名对流量分类路由
- 在 Chat Completions 后端上代答 Anthropic Messages 与 OpenAI Responses 客户端（含流式）
- 适配 Azure OpenAI、AWS Bedrock Converse、Google Vertex AI Gemini 等托管云端模型
- 通过 PostgreSQL 或 SQLite 持久化并恢复 OpenAI Responses 状态

## 适用场景

- 在不改客户端代码的情况下切换或混合多个模型后端
- 为 Codex、Claude Code 等编码客户端统一接入网关
- 对代理与 MCP/A2A 流量执行令牌限额、guardrails 与计量策略

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L9: **Praxis AI is an AI gateway built on
> L87: Clients keep their provider-native protocols while Praxis AI classifies,

## 星数曲线

```mermaid
xychart-beta
    title "praxis-proxy/ai 星数(近 16 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23"]
    y-axis "stars" 44 --> 62
    line [45, 46, 49, 50, 51, 52, 53, 52, 53, 55, 56, 57, 58, 60, 61, 61]
```

2026-11-24 45 → 2026-12-23 61（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `264531dd2b0a` · [字段定义](../../DATASET.md)*
