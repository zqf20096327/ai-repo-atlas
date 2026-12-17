# freelensapp/freelens-ai-extension

⭐ 38 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/freelensapp/freelens-ai-extension) · [官网](https://freelens.app/) · 组织维护

**在 Freelens 中用自然语言管理 Kubernetes 集群的 AI 扩展**

作为 Freelens 主程序的扩展运行，本身不运行模型，而是将用户提示与集群上下文发送到 OpenAI Chat Completions / Responses API 兼容的端点并渲染响应；agent 逻辑（LangGraph supervisor、集群工具、结构化输出、human-in-the-loop 审批）在扩展主进程内执行。通过工具对任意 Kubernetes 资源执行 list/get/create/update/patch/delete、读取 Pod 日志、就地扩缩容等操作；所有变更经 YAML 审批门并保留变更前备份。需 Freelens >= 2.0.0 与标准 API key，模型列表可在偏好中编辑。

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

- 通过工具对任意 Kubernetes 资源（含 CRD）执行增删改查与 scale/resize 操作
- 每个变更经 YAML 渲染审批门，变更前展示当前状态以便回退
- 支持 OpenAI 兼容端点，可经 LiteLLM 网关或本地 Ollama 接入其他模型
- 按集群隔离的持久化会话，带 token 计数与成本估算

## 适用场景

- 用自然语言查询、解释并修改集群资源
- 排查 CrashLoopBackOff 等 Pod 问题并分析告警事件
- 通过本地 Ollama 模型在离线环境操作集群
- 经 LiteLLM 网关统一接入多个模型供应商

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L78: Freelens AI is a **client of a large language model API**. It does not run a
> L80: provider and renders the response. The agent logic (the LangGraph supervisor,
> L9: Freelens AI is an extension for Freelens that brings

## 星数曲线

```mermaid
xychart-beta
    title "freelensapp/freelens-ai-extension 星数(近 3 点)"
    x-axis ["2026-11-18", "2026-12-14", "2026-12-17"]
    y-axis "stars" 36 --> 39
    line [37, 38, 38]
```

2026-11-18 37 → 2026-12-17 38（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `e62e984483e3` · [字段定义](../../DATASET.md)*
