# api7/aisix

⭐ 256 · Rust · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/api7/aisix) · [官网](https://api7.ai/ai-gateway)

**面向平台团队的 LLM/AI agent 流量统一网关**

用 Rust 编写的 AI 网关，以单个静态二进制运行，在多个模型提供方前面提供统一的 OpenAI 兼容 API。功能包括路由与故障转移（六种策略）、速率与并发限制、输入输出内容护栏、精确匹配缓存、MCP 与 A2A 代理、入站 API key/OIDC 认证以及 Prometheus/OTLP 可观测性。配置通过 resources.yaml 声明并支持 SIGHUP 热重载，或多副本集群通过 etcd；控制平面功能（预算、仪表盘）属于商业化版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 与 Anthropic 双线格式接入，客户端指向单一 base_url 即可切换模型
- 六种路由策略（加权轮询、一致性哈希、failover、least_cost/latency/busy）与 ensemble 模型
- 护栏支持 Presidio、Lakera、OpenAI Moderation、Bedrock Guardrails、Azure AI Content Safety 等
- MCP 网关（/mcp）与 A2A agent 网关（/a2a/:agent），配网关持有凭证与工具命名空间

## 适用场景

- 为平台团队提供统一入口，管理多个 LLM 提供方的流量与配额
- 在输入输出侧执行 PII 检测与内容策略
- 为上游 MCP 服务器与 A2A agent 提供带鉴权的代理入口
- 多副本集群下用 etcd 共享网关配置与限流计数

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L26: gateway puts a single, OpenAI-compatible API in front of every LLM provider — OpenAI,
> L28: endpoint. It gives platform teams one place to route, govern, secure, and observe LLM
> L105: - **Production controls built in.** Routing & failover, rate limits, guardrails, caching,

## 星数曲线

```mermaid
xychart-beta
    title "api7/aisix 星数(近 14 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-22", "2026-12-23", "2026-12-26"]
    y-axis "stars" 234 --> 258
    line [236, 238, 239, 241, 243, 244, 247, 250, 251, 252, 254, 255, 256, 256]
```

2026-11-27 236 → 2026-12-26 256（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `5facdd2032cb` · [字段定义](../../DATASET.md)*
