# guard-spec/guard-spec

⭐ 22 · Go · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/guard-spec/guard-spec) · [官网](https://guardspec.io) · 组织维护

**自托管提示注入防火墙：为 LLM 应用拦截注入与外泄**

用 Go 编写的自托管网关，部署在应用与 LLM API 之间，检查用户消息、工具结果、检索文档和 MCP 工具描述中的提示注入，并对模型输出检查外泄链接、个人数据与泄漏金丝雀值。检测由三层融合：L1 规则、自研 ONNX 分类器（intfloat/multilingual-e5-small 微调 INT8）、L3 攻击样本相似度；策略编译为 CEL。以两个 Go 服务配合 Postgres 运行，提供 OpenAI 兼容 API、管理 UI、告警与 SSO/SCIM。支持英语和越南语，v0.11.2 处于 pre-1.0 阶段，API 与数据库 schema 仍可能变动。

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

- 三层融合检测：规则、自研 ONNX 分类器、攻击样本相似度
- OpenAI 兼容与 Anthropic Messages API，改 base URL 即可接入，多上游路由
- 输出防护：外泄链接、个人数据、流式输出下的泄漏检测
- 告警通道覆盖 Telegram/Slack/Teams/PagerDuty/SIEM webhook 等，支持 OIDC/SAML SSO 与 SCIM

## 适用场景

- 为自建聊天机器人、RAG 系统或 agent 拦截提示注入
- 服务越南语用户团队的注入检测（含无变音符号、teencode、leetspeak）
- 平台团队为多个内部团队/客户提供多租户策略与审计
- 安全团队接收被拦截/可疑请求的实时告警

## 场景标签

 · 领域:LLM 基础设施/安全防护

## 证据(README 行号)

> L8: Guard Spec is a self-hosted gateway that sits between your application and an
> L13: answer reaches your users. It is written in Go, runs as two services next to Postgres, and has
> L64: - OpenAI-compatible (chat completions, the Responses API and embeddings), and

## 星数曲线

```mermaid
xychart-beta
    title "guard-spec/guard-spec 星数(近 4 点)"
    x-axis ["2026-11-28", "2026-12-09", "2026-12-10", "2026-12-27"]
    y-axis "stars" 17 --> 23
    line [18, 21, 22, 22]
```

2026-11-28 18 → 2026-12-27 22（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `7844dd2a0218` · [字段定义](../../DATASET.md)*
