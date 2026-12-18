# theopenco/llmgateway

⭐ 1,784 · TypeScript · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/theopenco/llmgateway) · [官网](https://llmgateway.io) · 组织维护

**面向开发者的 LLM API 网关：统一接口路由管理多供应商请求**

开源 LLM API 网关，作为应用与各 LLM 供应商之间的中间件：将请求路由到 OpenAI、Anthropic、Google Vertex AI 等多个供应商，集中管理 API key，跟踪 token 用量与成本，分析性能指标。API 兼容 OpenAI 格式以便迁移。提供托管版（llmgateway.io）与自托管两种使用方式；自托管通过 Docker 运行统一镜像（含 PostgreSQL、Redis 卷），开发环境用 pnpm 构建 monorepo（Next.js 前端、Hono 后端、网关路由服务）。采用双许可，企业功能包括计费管理、全量请求留存、团队组织管理等。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 API 接口，兼容 OpenAI API 格式以便迁移
- 多供应商路由：OpenAI、Anthropic、Google Vertex AI 等
- 用量分析：跟踪请求数、token、响应时间与成本
- 提供托管版与 Docker 自托管两种部署方式

## 适用场景

- 用一个网关统一接入多个 LLM 供应商并管理 API key
- 跟踪和分析团队 LLM 调用的用量与成本
- 在不改代码的情况下切换或对比不同模型

## 场景标签

`模型网关` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L3: LLM Gateway is an open-source API gateway for Large Language Models (LLMs). It acts as a middleware between your app
> L82: - `apps/gateway`: API gateway for routing LLM requests
> L94: LLMGateway is available under a dual license:

## 星数曲线

```mermaid
xychart-beta
    title "theopenco/llmgateway 星数(近 23 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 1744 --> 1787
    line [1747, 1748, 1752, 1754, 1755, 1756, 1758, 1763, 1764, 1765, 1767, 1768, 1769, 1772, 1773, 1774, 1775, 1776, 1779, 1781, 1780, 1782, 1784]
```

2026-11-18 1,747 → 2026-12-18 1,784（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `19698f3e29b1` · [字段定义](../../DATASET.md)*
