# GoogleCloudPlatform/kubectl-ai

⭐ 7,606 · Go · Apache-2.0 · 推送 2026-11-27 · [GitHub](https://github.com/GoogleCloudPlatform/kubectl-ai) · 组织维护

**AI 驱动的 Kubernetes 命令行助手：自然语言转 kubectl 操作**

Google Cloud Platform 维护的 kubectl 插件/CLI，用 LLM 将自然语言意图转为 Kubernetes 操作，内置 kubectl 与 bash 工具，支持自定义工具扩展。支持 Gemini（默认）、Vertex AI、Azure OpenAI、OpenAI、Grok、AWS Bedrock 及本地 ollama/llama.cpp，兼容 OpenAI 兼容 API（如阿里云 qwen）。提供交互式与单次任务模式、会话持久化、Docker 镜像、MCP 客户端/服务器模式（可将 kubectl 工具暴露给 Claude/Cursor/VS Code）。需本机已安装并配置 kubectl。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言转 Kubernetes 操作，内置 kubectl 与 bash 工具
- 多 LLM 提供商：Gemini/VertexAI/Azure OpenAI/OpenAI/Grok/Bedrock 及本地 ollama/llama.cpp
- MCP 双模式：作为客户端接入外部 MCP 服务器，也可作为服务器向 Claude/Cursor 等暴露 kubectl 工具
- 会话持久化与 YAML 配置文件（命令行/配置/环境变量三层配置）

## 适用场景

- 用自然语言查询和操作 Kubernetes 集群
- 让 AI 解释报错日志或 Pod 状态
- 通过 MCP 把 kubectl 工具接入 Claude、Cursor 等 AI 客户端

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L8: `kubectl-ai` acts as an intelligent interface, translating user intent into
> L71: `kubectl-ai` supports AI models from `gemini`, `vertexai`, `azopenai`, `openai`, `grok`, `bedrock` and local LLM pr
> L237: `kubectl-ai` leverages LLMs to suggest and execute Kubernetes operations using a set of powerful tools. It comes w

## 星数曲线

```mermaid
xychart-beta
    title "GoogleCloudPlatform/kubectl-ai 星数(近 21 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 7591 --> 7609
    line [7592, 7593, 7597, 7596, 7595, 7597, 7592, 7599, 7602, 7603, 7604, 7603, 7606, 7608, 7606, 7605, 7606, 7604, 7605, 7607, 7606]
```

2026-10-27 7,592 → 2026-11-29 7,606（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-10-20 · 置信度 high · 依据 README sha `d45e5b3f70db` · [字段定义](../../DATASET.md)*
