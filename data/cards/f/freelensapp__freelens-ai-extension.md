# freelensapp/freelens-ai-extension

⭐ 38 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/freelensapp/freelens-ai-extension) · [官网](https://freelens.app/) · 组织维护

**Freelens 的 AI 扩展：自然语言操作 Kubernetes 集群**

面向 Freelens 平台的 AI 扩展，将 LLM 客户端嵌入 Kubernetes 管理工作流。扩展本身不运行模型，而是作为模型 API 的客户端，把用户提示与集群上下文发送给 OpenAI Chat Completions/Responses 兼容端点，并在 Freelens 主进程内运行 agent 逻辑（LangGraph supervisor、集群工具、结构化输出、人工审批）。工具覆盖任意 Kubernetes 资源的增删改查、Pod 日志、原地扩容、优雅驱逐等；所有变更需经审批门并附备份。内置仅启用 OpenAI provider，其他 provider 须经 OpenAI 兼容网关或本地端点接入；模型须支持 tool calling。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言读写 Kubernetes 任意资源（含 CRD），经 LangGraph supervisor 驱动工具调用
- 人工审批门：变更以 YAML 呈现，批准后才应用，且修改前展示可回退的当前状态
- 支持经 OpenAI 兼容网关（如 LiteLLM）接入 Anthropic/DeepSeek/Qwen 等 provider，也支持本机 Ollama 端点
- 会话持久化、按集群隔离上下文、token 计数与费用估算

## 适用场景

- 用对话方式排查 Pod 异常并读取容器日志
- 让 agent 起草并经审批后修改 Deployment 副本数或资源配额
- 通过 LiteLLM 网关用公司既有模型账号管理集群
- 本机 Ollama 运行支持工具调用的模型做离线集群问答

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L80: Freelens AI is a **client of a large language model API**. It does not run a
> L83: the cluster tools, structured output, and human-in-the-loop approvals) runs
> L238: Talk to your cluster in natural language. The agent reads, explains, and (with

## 星数曲线

```mermaid
xychart-beta
    title "freelensapp/freelens-ai-extension 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-14", "2026-12-24"]
    y-axis "stars" 36 --> 39
    line [37, 38, 38]
```

2026-11-25 37 → 2026-12-24 38（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `6e3fb53ce2b6` · [字段定义](../../DATASET.md)*
