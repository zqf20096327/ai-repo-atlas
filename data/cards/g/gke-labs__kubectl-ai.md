# gke-labs/kubectl-ai

⭐ 7,609 · Go · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/gke-labs/kubectl-ai) · 组织维护

**Kubernetes 运维的 AI 命令行助手：把自然语言转成集群操作**

以 CLI/kubectl 插件形式运行的 Kubernetes AI 助手，将用户意图翻译为 Kubernetes 操作；内置 kubectl 与 bash 工具，支持自定义工具与 MCP 客户端/服务器两种模式。支持 Gemini、VertexAI、Azure OpenAI、OpenAI、Grok、Bedrock 及 ollama、llama.cpp 等本地模型，可用 YAML 配置文件与环境变量配置。提供交互式聊天、单次任务、stdin 管道、会话持久化恢复，以及带 Web UI 的 Docker 独立运行环境。要求已安装并配置 kubectl。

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

- 支持多模型后端：Gemini/VertexAI/Azure OpenAI/OpenAI/Grok/Bedrock 及 ollama、llama.cpp 本地运行
- 内置 kubectl 与 bash 工具，支持自定义工具配置与 MCP 客户端/服务器模式
- 交互式多轮对话、stdin 管道输入与跨接口的会话持久化恢复
- 可经 Krew 安装为 kubectl 插件（kubectl ai），并提供 Docker 镜像与 Web UI

## 适用场景

- 用自然语言查询和管理 Kubernetes 集群中的应用与日志
- 把 kubectl-ai 作为 MCP 服务器，向 Claude、Cursor、VS Code 等客户端暴露 kubectl 工具
- 在本地用 ollama/llama.cpp 模型离线驱动集群运维操作
- 按需扩展自定义工具接入自己的运维脚本

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L8: `kubectl-ai` acts as an intelligent interface, translating user intent into
> L71: `kubectl-ai` supports AI models from `gemini`, `vertexai`, `azopenai`, `openai`, `grok`, `bedrock` and local LLM pr
> L237: `kubectl-ai` leverages LLMs to suggest and execute Kubernetes operations using a set of powerful tools. It comes w


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `54ed448c808a` · [字段定义](../../DATASET.md)*
