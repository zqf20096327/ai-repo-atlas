# identArk/identark

⭐ 20 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/identArk/identark) · [官网](https://identark.io) · 组织维护

**给 AI Agent 的凭据隔离网关 SDK：能力按需授予并留审计**

实现 AgentGateway Protocol 的 Python SDK，在 Agent 逻辑与外部世界之间提供网关层：本地用 DirectGateway（开发者自带 API key、内存历史），生产用 ControlPlaneGateway（Agent 进程零密钥，凭据留在控制面，历史由网关持有）。对支付、退款等动作经 request_capability 申请，执行前应用预算、审批与幂等键。内置成本追踪、MockGateway 测试、自定义定价表与完整类型标注，支持 LangChain/LlamaIndex 等框架，另有 TypeScript 同构 npm 包。要求 Python 3.10+。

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

- ControlPlaneGateway 使 Agent 进程零凭据，动作执行前施加预算与人工审批
- 同一套 Agent 代码在本地与生产网关间仅需改两行切换
- invoke_llm 返回单次成本、get_session_cost 返回会话累计
- 支持 OpenAI/Anthropic/Gemini/Mistral/Ollama 及任意 OpenAI 兼容端点

## 适用场景

- 让 Agent 调用支付/云服务 API 而不在进程内暴露密钥
- 按预算上限和人工审批治理 Agent 的敏感操作
- 在 UK/EU 数据驻留要求下将推理切换到本地或欧盟厂商
- 用 MockGateway 在测试套件中无 LLM 调用地验证 Agent 行为

## 场景标签

 · 领域:Agent 基础设施/安全

## 证据(README 行号)

> L25: The SDK implements the **AgentGateway Protocol** — a clean interface between your agent logic and the outside world
> L136: - **Zero-secret agents** — `ControlPlaneGateway` holds no API keys, database credentials, or cloud tokens
> L138: - **Framework-agnostic** — works with LangChain, LlamaIndex, raw API calls, or any custom agent framework

## 星数曲线

```mermaid
xychart-beta
    title "identArk/identark 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-10", "2026-12-22", "2026-12-26"]
    y-axis "stars" 15 --> 21
    line [16, 17, 18, 20, 20]
```

2026-11-27 16 → 2026-12-26 20（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `9f57ea629481` · [字段定义](../../DATASET.md)*
