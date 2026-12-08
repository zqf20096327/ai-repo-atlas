# Syntropylabs-ai/evalkit_sdk_py

⭐ 11 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/Syntropylabs-ai/evalkit_sdk_py) · [官网](https://syntropylabs.ai/docs) · 组织维护

**LLM 应用追踪与评测 SDK：记录 agent 行为并模拟评测**

SyntropyLabs 的 Python SDK，通过一次 init() 调用自动插桩 LLM 客户端、Agent 框架、向量库、HTTP、数据库与日志，将 span 批量导出到 SyntropyLabs 控制台；支持模拟用户与 agent 对话并评估回答，提供 evalkit 命令在 CI 中运行评测和测试语音机器人。跨度经后台线程批量导出，支持 fork 子进程、atexit/SIGTERM 冲刷与 OpenTelemetry 桥接；需 Python 3.9+ 与订阅 key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一次 init() 自动插桩 LLM 客户端、HTTP、数据库、日志与应用自身代码
- 自动接插 OpenAI、Anthropic、Bedrock、Ollama、Groq 等客户端及 LangChain/LlamaIndex 等框架
- 支持模拟用户对话评测与语音机器人通话测试
- 统一四种语言的 TTFT（首 token 时延）统计口径，记录流式首 token 时延

## 适用场景

- 在 CI 中对 AI agent 做回归评测
- 追踪生产环境中 LLM 应用的调用链、token 与成本
- 测试语音机器人并记录首 token 时延指标

## 场景标签

`LLM 可观测性` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: EvalKit is the SyntropyLabs SDK for Python LLM applications. It traces what your application does and sends the trac
> L40: - LLM clients: OpenAI (Chat Completions and Responses), Anthropic, Bedrock (`boto3` and `aiobotocore`), Google GenA
> L41: - Agent frameworks: LangChain and LangGraph (through LangChain callbacks), LiteLLM, LlamaIndex, Google ADK, the Cla

## 星数曲线

```mermaid
xychart-beta
    title "Syntropylabs-ai/evalkit_sdk_py 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-08"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-07 11 → 2026-12-08 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `ba903a260076` · [字段定义](../../DATASET.md)*
