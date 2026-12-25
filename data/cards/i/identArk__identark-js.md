# identArk/identark-js

⭐ 28 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/identArk/identark-js) · [官网](https://identark.io) · 个人维护

**零密钥 Agent 执行的 TypeScript SDK：经网关路由 LLM 调用**

TypeScript SDK，定义 AgentGateway 接口用于构建不持有密钥与状态的 agent。两种网关：DirectGateway 在本地直连 OpenAI/Anthropic/Mistral 或 OpenAI 兼容端点（Ollama、vLLM）；ControlPlaneGateway 生产环境经 IdentArk 控制面路由，代理密钥保留在控制面，动作执行前施加授权、预算与人工审批，支付/退款等受治理动作带幂等键保护。提供流式输出、函数调用、成本计算、预签名 URL 文件访问与 MockGateway 单元测试，零运行时依赖。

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

- AgentGateway 接口可在本地 DirectGateway 与云端 ControlPlaneGateway 间替换
- 受治理动作：授权、预算、人工审批与幂等键在执行前生效
- 内置模型价格表与会话成本计算，本地 Ollama 计为 $0
- 零运行时依赖，原生 fetch，MockGateway 支持单元测试

## 适用场景

- 让 AI agent 代为执行支付、退款等动作而代码中不存放平台密钥
- 本地开发用 Ollama/vLLM，生产切换到控制面路由
- 对 agent 的多轮对话与函数调用逻辑做单元测试
- 跟踪多轮会话的 token 成本

## 场景标签

`Agent 框架` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: A TypeScript SDK for building agents that hold zero secrets and maintain zero state. Route requests through your own
> L12: - **DirectGateway**: Call OpenAI, Anthropic, Mistral, or any OpenAI-compatible endpoint (Ollama, vLLM) directly
> L100: GitHub or AWS) stays in IdentArk. Grants, budgets and human approval apply

## 星数曲线

```mermaid
xychart-beta
    title "identArk/identark-js 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-03", "2026-12-25"]
    y-axis "stars" 26 --> 29
    line [27, 28, 28]
```

2026-11-26 27 → 2026-12-25 28（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `ec142b828c64` · [字段定义](../../DATASET.md)*
