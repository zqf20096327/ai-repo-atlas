# inference-gateway/inference-gateway

⭐ 213 · Go · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/inference-gateway/inference-gateway) · [官网](https://docs.inference-gateway.com) · 组织维护

**统一多家 LLM 提供商的 OpenAI 兼容 API 网关**

以 Go 编写的代理服务器，把多家语言模型 API 统一到一个 OpenAI 兼容端点之后，客户端通过 provider/model 前缀或 ?provider= 参数路由请求。功能覆盖函数调用、MCP 工具聚合与 MCP/A2A 服务端点、OPA/Rego 护栏与 PII 检测、流式输出、视觉/多模态、OIDC 认证与 TLS，内置 whisper-tiny/qwen3-tts/musetalk 本地引擎。支持 Docker/Compose 与 Kubernetes Operator 部署，提供 OpenTelemetry 指标与 agentic CLI。自托管、零数据收集、Apache 2.0 许可。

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

- 一个 OpenAI 兼容端点统一 18 家提供商，含 Ollama、llama.cpp 等本地方案
- MCP 集成：自动发现 MCP 服务器工具，网关自身可作 MCP 服务器（POST /mcp）
- A2A 服务器：单一 /a2a 端点经统一鉴权与护栏转发到注册 agent
- OPA/Rego 护栏、OIDC 认证、OpenTelemetry 指标等企业特性

## 适用场景

- 为应用提供统一入口接入多家 LLM 提供商，切换模型不改客户端代码
- 在 Kubernetes 上水平扩展部署 LLM 网关
- 集中管理 API key、鉴权、护栏与遥测
- 通过 MCP 聚合多个工具服务器供 LLM 调用

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  An open-source, cloud-native, high-performance gateway unifying multiple LLM providers behind one OpenAI-compatible
> L27: The Inference Gateway is a proxy server designed to facilitate access to various
> L41: |🌐 **MCP Support**|Full Model Context Protocol integration - tools from MCP servers are discovered and exposed to L

## 星数曲线

```mermaid
xychart-beta
    title "inference-gateway/inference-gateway 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-06", "2026-12-10", "2026-12-30", "2026-12-31"]
    y-axis "stars" 210 --> 214
    line [211, 212, 211, 212, 213, 213]
```

2026-12-02 211 → 2026-12-31 213（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `38a539fff912` · [字段定义](../../DATASET.md)*
