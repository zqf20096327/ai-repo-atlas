# theagentrouter/agent-router

⭐ 2,483 · Go · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/theagentrouter/agent-router) · [官网](https://theagentrouter.ai/) · 组织维护

**平台团队的 AI 流量网关：统一接入各家生成式 AI 服务**

基于 Envoy Gateway 构建的 AI/Agent 流量控制面（前身为 Envoy AI Gateway，现属 Agentic AI Foundation）。为应用团队提供统一的 OpenAI 兼容 API，覆盖托管服务商、自托管推理与 MCP 服务器；平台团队集中管理凭证、路由、配额、故障转移与用量归因。提供两层网关模式：一级网关负责认证、顶层路由与全局限流，二级网关对自托管模型提供细粒度控制与 endpoint picker。可单机运行（aigw CLI）或部署于 Kubernetes。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一的 OpenAI 兼容 API 接入托管与自托管模型及 MCP 服务器
- 两层网关模式：认证/限流/路由与自托管推理的细粒度控制分层
- 由 Envoy 强制执行凭证、配额、故障转移与用量归因
- 从 Envoy AI Gateway 更名，CRD、CLI、镜像与许可（Apache 2.0）均不变

## 适用场景

- 为多个模型服务商提供统一 API 入口并集中管理密钥
- 在 Kubernetes 上用 Envoy Gateway 管理自托管推理集群的流量
- 跨服务商配置配额、限流与故障转移
- 对多团队的 AI 调用做用量归因与配额分配

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7:  The open source control plane for AI and agent traffic, powered by Envoy.
> L18: Agent Router gives application teams one consistent, OpenAI-compatible API for every model and tool, from hosted pr
> L42: Then point any OpenAI-compatible client at `http://localhost:1975/v1`. See the CLI guide for installation and provi

## 星数曲线

```mermaid
xychart-beta
    title "theagentrouter/agent-router 星数(近 26 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 2265 --> 2502
    line [2323, 2328, 2284, 2368, 2381, 2384, 2390, 2395, 2400, 2405, 2409, 2413, 2421, 2423, 2426, 2429, 2433, 2438, 2447, 2452, 2457, 2458, 2462, 2470, 2481, 2483]
```

2026-11-01 2,323 → 2026-12-04 2,483（+160）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `b47603e75acc` · [字段定义](../../DATASET.md)*
