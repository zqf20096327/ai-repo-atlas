# voidmind-io/voidllm

⭐ 149 · Go · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/voidmind-io/voidllm) · [官网](https://voidllm.ai) · 组织维护

**自托管 LLM 代理与 AI 网关：密钥管理、路由与用量追踪**

用 Go 编写的自托管 LLM 代理，部署在应用与 LLM 提供商之间，提供 OpenAI 兼容接口及面向 Claude Code/Codex CLI 的原生端点。核心机制包括模型别名路由、多部署负载均衡与自动故障转移、org/team/user/key 四级 RBAC、速率限制与 token 预算、用量与成本追踪。零知识架构不存储任何 prompt/响应内容，仅记录元数据。支持 Docker、Helm、二进制与源码部署；付费版提供成本报告、SSO/OIDC、审计日志、OpenTelemetry 等功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零知识代理架构：不存储、记录或持久化 prompt/响应内容，仅追踪元数据
- 多提供商路由：OpenAI、Anthropic、Azure、Gemini、Vertex AI、AWS Bedrock、Ollama、vLLM 及自定义端点
- 模型别名 + 多部署负载均衡（round-robin/least-latency/weighted/priority）与自动故障转移
- MCP 网关：内置管理工具，代理外部 MCP 服务器，WASM 沙箱 Code Mode 编排多工具调用

## 适用场景

- 为团队统一管理多个 LLM 提供商的 API 密钥与访问控制
- 合规或隐私场景下需要不记录 prompt 内容的自托管网关
- 通过模型别名和负载均衡在不改动客户端的情况下切换或冗余部署提供商
- 用 RBAC、速率限制和 token 预算控制组织内 LLM 开销

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L15: VoidLLM is a self-hosted LLM proxy that sits between your applications and LLM providers - OpenAI, Anthropic, Azure
> L49: Your apps speak the OpenAI API to VoidLLM. It authenticates the key, applies RBAC, rate limits and budgets, resolve

## 星数曲线

```mermaid
xychart-beta
    title "voidmind-io/voidllm 星数(近 8 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-23", "2026-11-27", "2026-12-02", "2026-12-05"]
    y-axis "stars" 143 --> 151
    line [145, 144, 147, 148, 149, 150, 149, 149]
```

2026-11-02 145 → 2026-12-05 149（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `40e1b4ce041b` · [字段定义](../../DATASET.md)*
