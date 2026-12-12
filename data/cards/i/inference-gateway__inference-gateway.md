# inference-gateway/inference-gateway

⭐ 212 · Go · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/inference-gateway/inference-gateway) · [官网](https://docs.inference-gateway.com) · 组织维护

**统一多家 LLM 提供商的云原生 API 网关**

用 Go 编写的代理服务器，将多家语言模型 API 统一到一个 OpenAI 兼容端点之后，覆盖 OpenAI、Anthropic、Groq、Cohere、Ollama、DeepSeek 等 18 家提供商。支持函数调用、MCP 工具聚合、A2A 转发、OPA/Rego 守护策略与 PII 检测、流式输出、多模态请求，以及图像/语音/转录/视频等兼容端点。配置通过环境变量完成，提供 OIDC 认证、TLS、Prometheus 指标与 Kubernetes Operator 部署，Apache 2.0 许可、自托管、~10MB 下载体积。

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

- 一个 OpenAI 兼容端点统一 18 家 LLM 提供商
- MCP 中间件自动发现工具并可在 POST /mcp 作为 MCP 服务器
- OPA/Rego 策略、密钥与 PII 检测的守护层
- Kubernetes Operator 部署与 HPA 横向扩展

## 适用场景

- 为多个 LLM 提供商维护单一统一 API 入口
- 在企业内网自托管网关并启用 OIDC 认证与守护策略
- 聚合多个 MCP 服务器的工具供 LLM 调用
- 通过模型别名池做轮询路由分发请求

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  An open-source, cloud-native, high-performance gateway unifying multiple LLM providers behind one OpenAI-compatible
> L27: The Inference Gateway is a proxy server designed to facilitate access to various
> L41: |🌐 **MCP Support**|Full Model Context Protocol integration - tools from MCP servers are discovered and exposed to L

## 星数曲线

```mermaid
xychart-beta
    title "inference-gateway/inference-gateway 星数(近 9 点)"
    x-axis ["2026-11-13", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-27", "2026-12-03", "2026-12-06", "2026-12-10", "2026-12-12"]
    y-axis "stars" 207 --> 214
    line [213, 212, 208, 210, 211, 212, 211, 212, 212]
```

2026-11-13 213 → 2026-12-12 212（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `b4b02d5783c5` · [字段定义](../../DATASET.md)*
