# shaharia-lab/ferrox

⭐ 10 · Rust · MIT · 推送 2026-12-15 · [GitHub](https://github.com/shaharia-lab/ferrox) · 组织维护

**Rust 编写的无状态 LLM API 网关，统一接入多家模型服务商**

位于 LLM 提供商 API 之前的 HTTP 网关，对外暴露 OpenAI 兼容接口，将请求路由到 Anthropic、OpenAI、Gemini、AWS Bedrock。支持三种客户端方言（/v1/chat/completions、/v1/responses、/anthropic/v1/messages），提供轮询/加权/故障转移路由策略、熔断器、按 key 限流、虚拟密钥与 SSE 流式透传；内置 Prometheus 指标、JSON 日志与 OpenTelemetry 追踪。无状态、无锁、水平扩展设计。安装方式含预编译二进制、Homebrew、Docker 与源码构建，附控制面管理 UI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容 API，客户端无需改动即可接入多提供商
- 三种客户端方言（含 Codex CLI 的 Responses API 与 Claude Code 端点），每个提供商均可服务
- 路由策略：round-robin、加权、故障转移、随机，配 fallback 链与每提供商熔断器
- 虚拟密钥支持按模型的访问控制与限流

## 适用场景

- 用统一网关在多家 LLM 提供商之间路由并做故障转移
- 为团队下发带访问范围控制的虚拟 API key
- 通过网关让 Codex CLI 或 Claude Code 调用不同后端提供商
- 用 Prometheus/Grafana/OpenTelemetry 监控 LLM 流量

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L6: Ferrox is a stateless, horizontally-scalable LLM API gateway written in Rust. It exposes an OpenAI-compatible API an
> L11: - **Three client dialects** - `/v1/chat/completions`, `/v1/responses` (Responses API, Codex CLI) and `/anthropic/v1

## 星数曲线

```mermaid
xychart-beta
    title "shaharia-lab/ferrox 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-24"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-20 10 → 2026-12-24 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `a481243299dd` · [字段定义](../../DATASET.md)*
