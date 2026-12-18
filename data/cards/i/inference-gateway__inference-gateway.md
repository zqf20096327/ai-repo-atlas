# inference-gateway/inference-gateway

⭐ 212 · Go · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/inference-gateway/inference-gateway) · [官网](https://docs.inference-gateway.com) · 组织维护

**为开发者提供统一多家 LLM 供应商的云原生 API 网关**

用 Go 编写的代理服务器，把 OpenAI、Anthropic、Groq、Cohere、Ollama、llama.cpp、DeepSeek 等多家 LLM 供应商统一到单一 OpenAI 兼容端点之后，支持流式输出、function calling、视觉多模态、MCP 与 A2A 服务端模式，并提供 OPA/Rego 守护栏、OIDC 认证、OpenTelemetry 指标等企业功能。通过环境变量配置 API key，提供 Docker/Compose 与 Kubernetes Operator 部署方式，压缩包约 10MB，Apache 2.0 许可、自托管、零数据收集。另提供管理用 CLI 工具。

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

- 统一 OpenAI 兼容端点接入 18 家 LLM 供应商
- MCP 服务器自动发现工具并暴露给 LLM，同时可作为 MCP 服务端
- OPA/Rego 策略、密钥与 PII 检测的守护栏机制
- Kubernetes Operator 部署与 HPA 水平扩展

## 适用场景

- 用一个 API 端点接入多家 LLM 供应商并按需切换
- 自托管场景下聚合本地 Ollama 与云端模型
- 为 agent 应用提供带认证与守护栏的统一推理入口

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L27: The Inference Gateway is a proxy server designed to facilitate access to various
> L39: |🔀 **Unified API**|One OpenAI-compatible endpoint for OpenAI, Anthropic, Groq, Cohere, Ollama, Ollama Cloud, llama.
> L41: |🌐 **MCP Support**|Full Model Context Protocol integration - tools from MCP servers are discovered and exposed to L

## 星数曲线

```mermaid
xychart-beta
    title "inference-gateway/inference-gateway 星数(近 8 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-27", "2026-12-03", "2026-12-06", "2026-12-10", "2026-12-18"]
    y-axis "stars" 207 --> 213
    line [212, 208, 210, 211, 212, 211, 212, 212]
```

2026-11-19 212 → 2026-12-18 212（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `eb1fd28c269c` · [字段定义](../../DATASET.md)*
