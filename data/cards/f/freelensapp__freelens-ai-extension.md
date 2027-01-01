# freelensapp/freelens-ai-extension

⭐ 38 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/freelensapp/freelens-ai-extension) · [官网](https://freelens.app/) · 组织维护

**Freelens 的 Kubernetes 集群 AI 助手扩展：用自然语言查询和操作集群**

作为 Freelens 的扩展提供集群内 AI 聊天 Agent：Agent 自带读取资源、日志、事件及增删改查 Kubernetes 资源的工具，也可调用 kubectl 和 helm；每次变更默认需用户批准，支持 Manual/Accept edits/Auto/YOLO 四种授权级别。只需一个支持工具调用的 LLM API，Agent 与工具内置于扩展，无需另装服务。API key 经系统密钥库加密存储，对话按集群持久化并支持上下文压缩与费用估算。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent 内置 Kubernetes 工具：任意资源 CRUD、Pod 日志过滤、扩缩容与就地改资源
- 变更前逐项审批，四级授权模式（Manual 到 YOLO）
- 支持 OpenAI/Anthropic/Gemini API、Ollama/LM Studio 本地模型及 LiteLLM 网关
- API key 经 macOS Keychain/DPAPI/GNOME Keyring 等系统密钥库加密

## 适用场景

- 用自然语言排查 Pod 失败原因并查看相关日志
- 让 Agent 生成并经我确认后修改集群资源
- 通过本地 Ollama 模型离线查询集群状态
- 对单个对象用 Ask AI 提出预设的上下文问题

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L11: Freelens AI is a chat with an AI agent in every cluster of
> L16: **All it needs is an LLM API.** The agent and its Kubernetes tools are part of the
> L17: extension, so there is no other AI agent, command line tool or server to install.

## 星数曲线

```mermaid
xychart-beta
    title "freelensapp/freelens-ai-extension 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-14", "2027-01-01"]
    y-axis "stars" 36 --> 39
    line [37, 38, 38]
```

2026-12-03 37 → 2027-01-01 38（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `5cb83163eca1` · [字段定义](../../DATASET.md)*
