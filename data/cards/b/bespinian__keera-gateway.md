# bespinian/keera-gateway

⭐ 15 · Go · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/bespinian/keera-gateway) · [官网](https://keera.ch/en/gateway) · 组织维护

**企业级 LLM 网关：为内部所有模型调用提供统一端点**

以单个静态 Go 二进制部署在自有基础设施或瑞士数据中心的 AI 网关，为所有调用模型的工具提供统一地址。支持 OpenAI、Anthropic Messages 与 Responses API，覆盖 embeddings、reranking 与转录请求，保留原生 API 以维持 prompt caching 等特性。提供按组织/项目/key 的护栏、预算与限流、模型别名切换、请求内容过滤器、路由链，以及对 MCP server 的同等管控；附带控制面板、请求日志与 CLI 报告。以 Docker/podman compose 方式运行，依赖 Postgres。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一端点代理 OpenAI、Anthropic Messages 与 Responses API 及 embeddings/reranking/转录
- 按组织/项目/key 的护栏、预算与限流，权限只能收窄不能放宽
- 别名切换后端模型无需开发者改动；过滤器可先以 shadow 模式运行
- MCP server 与模型接受相同的护栏、过滤与日志管控

## 适用场景

- 企业内为多个团队统一管理模型访问权限、预算与限流
- 在不改代码的情况下更换请求背后的模型
- 从请求中过滤凭证或 IBAN 等敏感内容
- 将 Claude Code 等客户端接入统一管控网关

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: One static Go binary in front of every model you run yourself and every one you
> L25: It speaks the OpenAI, Anthropic Messages and Responses APIs, as well as
> L32: - **Guardrails, budgets and rate limits** on an organisation, a project or a

## 星数曲线

```mermaid
xychart-beta
    title "bespinian/keera-gateway 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-18", "2026-12-19", "2026-12-31"]
    y-axis "stars" 12 --> 16
    line [13, 14, 15, 15]
```

2026-12-02 13 → 2026-12-31 15（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `a69cf5b32758` · [字段定义](../../DATASET.md)*
