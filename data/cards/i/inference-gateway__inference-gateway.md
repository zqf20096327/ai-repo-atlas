# inference-gateway/inference-gateway

⭐ 211 · Go · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/inference-gateway/inference-gateway) · [官网](https://docs.inference-gateway.com) · 组织维护

**开发者用统一 OpenAI 兼容网关接入多家 LLM 提供商**

以 Go 编写的代理服务器，将 OpenAI、Anthropic、Groq、Cohere、Ollama、llama.cpp、DeepSeek 等 18 家 LLM 提供商统一到一个 OpenAI 兼容端点之后。支持函数调用、流式输出、视觉/多模态、MCP 工具集成与 A2A 中继，提供 OPA/Rego 守护策略、OIDC 认证、OpenTelemetry 指标、Kubernetes Operator 部署与环境变量配置。内置本地引擎（whisper-tiny、qwen3-tts、musetalk）可通过开关启用，附带 Agent CLI 工具，Apache 2.0 许可。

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

- 一个 OpenAI 兼容端点统一 18 家 LLM 提供商，按 model 前缀或 ?provider= 路由
- MCP 集成：自动发现 MCP 服务器工具并暴露给 LLM，网关自身可作 MCP 服务器
- A2A 服务器端点与注册表、OPA/Rego 守护策略、PII/密钥检测
- Kubernetes Operator 部署、HPA 水平扩展、Prometheus 指标与 OTLP 推送

## 适用场景

- 用一个端点和一套 API key 管理多个 LLM 提供商
- 在 K8s 上自托管部署并水平扩展推理接入层
- 为 agent 应用统一暴露 MCP 工具与 A2A 中继
- 本地 Ollama/llama.cpp 与云端提供商混合使用

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L27: The Inference Gateway is a proxy server designed to facilitate access to various
> L39: |🔀 **Unified API**|One OpenAI-compatible endpoint for OpenAI, Anthropic, Groq, Cohere, Ollama, Ollama Cloud, llama.
> L48: |☸️ **Kubernetes Ready**|Deploy with the Inference Gateway Operator and scale horizontally with HPA|

## 星数曲线

```mermaid
xychart-beta
    title "inference-gateway/inference-gateway 星数(近 11 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-27", "2026-12-03", "2026-12-06", "2026-12-07"]
    y-axis "stars" 207 --> 217
    line [216, 214, 212, 213, 212, 208, 210, 211, 212, 211, 211]
```

2026-11-07 216 → 2026-12-07 211（-5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `0cc13126be31` · [字段定义](../../DATASET.md)*
