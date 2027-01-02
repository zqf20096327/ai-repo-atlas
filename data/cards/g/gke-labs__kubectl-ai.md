# gke-labs/kubectl-ai

⭐ 7,623 · Go · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/gke-labs/kubectl-ai) · 组织维护

**面向 Kubernetes 用户的 AI CLI 助手，将自然语言转为 K8s 操作**

kubectl-ai 是一个 CLI 工具，充当用户意图与 Kubernetes 操作之间的接口，通过内置 kubectl/bash 工具由 LLM 建议并执行集群操作。支持 Gemini、OpenAI、Azure OpenAI、Bedrock、Grok 及 ollama/llama.cpp 本地模型，可经 krew 作为 kubectl 插件运行。提供交互式会话、会话持久化、自定义工具扩展、MCP 客户端与 MCP 服务端模式（含 OAuth 2.1 鉴权的 HTTP 端点）。前置要求 kubectl 已安装配置。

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

- 支持多 LLM 提供方与本地模型（ollama/llama.cpp）
- 内置 kubectl/bash 工具并支持自定义工具配置
- MCP 客户端与服务端双模式，可聚合外部工具
- 会话持久化与 kubectl 插件方式调用

## 适用场景

- 用自然语言查询和操作 Kubernetes 集群
- 在本地模型环境下离线执行集群运维问答
- 将 kubectl 工具通过 MCP 服务端暴露给其他 AI 客户端

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L8: `kubectl-ai` acts as an intelligent interface, translating user intent into
> L71: `kubectl-ai` supports AI models from `gemini`, `vertexai`, `azopenai`, `openai`, `grok`, `bedrock` and local LLM pr
> L237: `kubectl-ai` leverages LLMs to suggest and execute Kubernetes operations using a set of powerful tools. It comes w

## 星数曲线

```mermaid
xychart-beta
    title "gke-labs/kubectl-ai 星数(近 18 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 7608 --> 7625
    line [7609, 7611, 7610, 7611, 7612, 7614, 7615, 7614, 7613, 7614, 7612, 7618, 7620, 7621, 7622, 7623, 7624, 7624]
```

2026-12-04 7,609 → 2027-01-02 7,624（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `42478f9c5b76` · [字段定义](../../DATASET.md)*
