# inference-gateway/inference-gateway

⭐ 213 · Go · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/inference-gateway/inference-gateway) · [官网](https://docs.inference-gateway.com) · 组织维护

**统一多家 LLM 供应商的 OpenAI 兼容 API 网关**

用 Go 编写的代理服务器，将多家 LLM API 统一在一个 OpenAI 兼容端点之后，覆盖 OpenAI、Anthropic、Groq、Cohere、Ollama、llama.cpp、DeepSeek 等供应商。支持函数调用、MCP 工具集成、A2A 中继、流式输出、视觉/多模态、OPA/Rego 护栏、OIDC 认证与 OpenTelemetry 遥测。通过环境变量配置 API key，提供 Docker/Compose 与 Kubernetes Operator 部署路径，压缩包约 10MB，Apache 2.0 许可。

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

- 一个 OpenAI 兼容端点统一 18 家以上 LLM 供应商，按 model 前缀或 ?provider= 路由
- MCP 支持：自动发现并暴露 MCP 服务器工具，网关自身也可作为 MCP 服务器（POST /mcp）
- A2A 服务器端点（POST /a2a）中继调用到注册的 agent
- 内置 local/* 引擎：whisper-tiny 转录、qwen3-tts 语音、musetalk 唇形同步

## 适用场景

- 多个应用接入不同 LLM 供应商时统一认证、护栏与遥测
- 在本地 Ollama/llama.cpp 与云端供应商之间切换模型而不改客户端代码
- 为 agent 提供统一的 MCP 工具入口
- Kubernetes 环境中横向扩缩 LLM 网关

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
    x-axis ["2026-12-04", "2026-12-06", "2026-12-10", "2026-12-30", "2027-01-02"]
    y-axis "stars" 210 --> 214
    line [212, 211, 212, 213, 213]
```

2026-12-04 212 → 2027-01-02 213（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `8d0471e703ad` · [字段定义](../../DATASET.md)*
