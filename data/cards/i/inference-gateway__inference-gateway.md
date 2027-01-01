# inference-gateway/inference-gateway

⭐ 213 · Go · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/inference-gateway/inference-gateway) · [官网](https://docs.inference-gateway.com) · 组织维护

**云原生 LLM 网关：统一多供应商 API 为单一入口**

用 Go 编写的代理服务器，将 OpenAI、Anthropic、Groq、Cohere、Ollama、llama.cpp、DeepSeek 等多个 LLM 供应商整合在一个 OpenAI 兼容 API 之后，客户端按 `provider/model` 前缀路由请求。支持函数调用、流式输出、视觉/多模态、MCP 工具聚合（可作为 MCP 服务器）与 A2A 代理，内置 OPA/Rego 护栏、OIDC 认证、Prometheus/OpenTelemetry 遥测。以 Docker/Compose 与 Kubernetes Operator 部署，压缩后约 10MB，Apache 2.0 许可，自托管、零数据收集。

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

- 一个 OpenAI 兼容端点统一 18+ 家 LLM 供应商，含本地 Ollama 与 llama.cpp
- MCP/A2A 服务端能力与工具调用，护栏策略覆盖请求、响应与工具调用
- OIDC 认证、TLS、Prometheus 指标与 OTLP 推送等企业级配置
- 支持流式、视觉/多模态、语音转录/合成、图像与视频生成等端点

## 适用场景

- 为多个 LLM 供应商提供统一 API 入口并简化密钥与配置管理
- 在自托管环境中通过 Ollama/llama.cpp 使用本地模型
- 以 Kubernetes Operator 与 HPA 横向扩展推理网关
- 聚合多个 MCP 服务器为单一 JSON-RPC 入口供客户端使用

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  An open-source, cloud-native, high-performance gateway unifying multiple LLM providers behind one OpenAI-compatible
> L27: The Inference Gateway is a proxy server designed to facilitate access to various
> L41: |🌐 **MCP Support**|Full Model Context Protocol integration - tools from MCP servers are discovered and exposed to L

## 星数曲线

```mermaid
xychart-beta
    title "inference-gateway/inference-gateway 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-10", "2026-12-30", "2027-01-01"]
    y-axis "stars" 210 --> 214
    line [212, 211, 212, 213, 213]
```

2026-12-03 212 → 2027-01-01 213（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `81e0f0c92a30` · [字段定义](../../DATASET.md)*
