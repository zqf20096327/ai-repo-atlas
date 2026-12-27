# freelensapp/freelens-ai-extension

⭐ 38 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/freelensapp/freelens-ai-extension) · [官网](https://freelens.app/) · 组织维护

**Freelens 的 Kubernetes 集群 AI 聊天扩展，靠 LLM API 或本地模型运行**

面向 Freelens 用户的扩展：在每个集群中提供 AI agent 聊天，用自然语言询问集群状况，agent 读取资源、日志与事件并给出解释，变更前按审批模式请求确认。agent 与 Kubernetes 工具内置在扩展中，无需额外安装 agent 或服务器；只需一个支持 tool calling 的 LLM API，可接本地 Ollama/LM Studio、LiteLLM 网关或 OpenAI/Anthropic/Gemini。限制：依赖 Freelens >= 2.2.0，模型必须支持工具调用，本地模型上下文建议 16k 以上。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 agent 与 Kubernetes 工具，无需另装服务端
- 支持本地模型（Ollama/LM Studio）、网关与云端 API 三类接入
- 四级审批模式（Manual/Accept edits/Auto/YOLO），变更前展示 YAML 或 diff
- 可选接入 MCP 服务器扩展工具

## 适用场景

- 用自然语言排查 pod 失败等集群问题
- 让 agent 代为执行资源增删改并逐项审批
- 在本地模型上离线分析集群日志与事件
- 为 Event 警告一键生成解释分析

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L11: Freelens AI is a chat with an AI agent in every cluster of
> L16: **All it needs is an LLM API.** The agent and its Kubernetes tools are part of the

## 星数曲线

```mermaid
xychart-beta
    title "freelensapp/freelens-ai-extension 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-12-14", "2026-12-27"]
    y-axis "stars" 36 --> 39
    line [37, 38, 38]
```

2026-11-28 37 → 2026-12-27 38（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `17a2517c2526` · [字段定义](../../DATASET.md)*
