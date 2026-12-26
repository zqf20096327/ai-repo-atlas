# freelensapp/freelens-ai-extension

⭐ 38 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/freelensapp/freelens-ai-extension) · [官网](https://freelens.app/) · 组织维护

**Freelens 的 AI 扩展：自然语言管理 Kubernetes 集群**

面向 Freelens（Kubernetes 桌面客户端）的扩展，将 LLM Agent 嵌入集群工作流：用自然语言对话读取、解释并在人工批准后修改任意 Kubernetes 资源，支持 Pod 日志快照、正则过滤、Secret 键名可见/值需批准、调用集群终端的 kubectl 与 helm。扩展本身不运行模型，仅作为 LLM API 客户端，把提示与集群上下文发送给提供商并渲染响应，Agent 逻辑基于 Vercel AI SDK 在 Freelens 主进程运行。内置 OpenAI、Anthropic、Google Gemini 三个提供商，也可通过 OpenAI 兼容端点或 LiteLLM 网关接入其他模型；API key 经系统密钥库加密保存。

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

- 任意 Kubernetes 资源（含 CRD）的 list/get/create/update/patch/delete，经人工批准执行
- 支持 OpenAI、Anthropic、Gemini API 及任何 OpenAI Chat Completions 兼容端点（含 LiteLLM 网关）
- Ollama 本地模型可直接接入（需模型支持 tool calling）
- API key 经 macOS Keychain/Windows DPAPI/Linux 密钥库加密存储，或用环境变量提供

## 适用场景

- 用自然语言让 Agent 查询、解释和修改集群资源
- 排查 CrashLoopBackOff 等问题，读取上次实例的容器日志
- 通过 LiteLLM 网关或本地 Ollama 使用自定义/本地模型操作集群

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L11: Freelens AI is an extension for Freelens that brings
> L72: Freelens AI is a **client of a large language model API**. It does not run a
> L245: Talk to your cluster in natural language. The agent reads, explains, and (with

## 星数曲线

```mermaid
xychart-beta
    title "freelensapp/freelens-ai-extension 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-14", "2026-12-26"]
    y-axis "stars" 36 --> 39
    line [37, 38, 38]
```

2026-11-27 37 → 2026-12-26 38（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `94181aab5b91` · [字段定义](../../DATASET.md)*
