# inference-gateway/inference-gateway

⭐ 212 · Go · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/inference-gateway/inference-gateway) · [官网](https://docs.inference-gateway.com) · 组织维护

**统一多个 LLM 提供商的 OpenAI 兼容 API 网关**

用 Go 编写的代理服务器，将 OpenAI、Anthropic、Groq、Cohere、Ollama、llama.cpp、DeepSeek 等多家 LLM 提供商统一在单个 OpenAI 兼容端点之后；按模型名或查询参数推断并路由到对应提供商，支持流式输出、工具调用、MCP 与 A2A 协议、OPA/Rego 守护策略、OIDC 认证与 OpenTelemetry 监控。面向需要通过一个入口接入多家模型的开发者与运维方，可经 Docker Compose 部署，并提供 Kubernetes Operator 与 HPA 水平扩展方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 OpenAI 兼容端点覆盖 18 家提供商（含 Ollama、llama.cpp 等本地方案）
- MCP 服务器聚合与 A2A agent 中继端点
- OPA/Rego 策略、密钥与 PII 检测的请求/响应守护
- Prometheus 指标与 OTLP 推送，Kubernetes Operator 部署

## 适用场景

- 用统一 API 接入多家云端与本地 LLM 提供商
- 为团队部署带认证与守护策略的模型网关
- 通过 MCP 端点为客户端聚合多个 MCP 服务器的工具
- 以 Kubernetes Operator 方式横向扩展模型访问层

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L27: The Inference Gateway is a proxy server designed to facilitate access to various
> L5:  An open-source, cloud-native, high-performance gateway unifying multiple LLM providers behind one OpenAI-compatible
> L39: |🔀 **Unified API**|One OpenAI-compatible endpoint for OpenAI, Anthropic, Groq, Cohere, Ollama, Ollama Cloud, llama.

## 星数曲线

```mermaid
xychart-beta
    title "inference-gateway/inference-gateway 星数(近 11 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-27", "2026-12-03", "2026-12-05"]
    y-axis "stars" 207 --> 218
    line [217, 216, 214, 212, 213, 212, 208, 210, 211, 212, 212]
```

2026-11-02 217 → 2026-12-05 212（-5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `aa47419ba4a9` · [字段定义](../../DATASET.md)*
