# node-llm/node-llm

⭐ 42 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/node-llm/node-llm) · [官网](https://nodellm.dev) · 组织维护

**Node.js 后端优先的 LLM 编排 SDK，统一多供应商 API**

面向 Node.js 的 LLM 基础设施层：将 OpenAI、Anthropic、Gemini、DeepSeek、Bedrock、Ollama 等多供应商 1,000+ 模型接入统一 API，通过配置切换供应商而无需重写代码。提供统一聊天、流式输出、工具调用自动执行、MCP 接入、Zod 结构化输出、图像生成与音频转录接口；后端侧含中间件、ORM 持久化、VCR 式确定性测试、熔断与日志脱敏等可靠性机制。以 npm 包形式分发，附带 create-nodellm-app 脚手架与可运行 demo。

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

- 统一 API 覆盖 1,000+ 模型，配置切换供应商
- 工具定义一次、自动递归执行循环
- VCR 式录制回放的确定性测试与 ORM 持久化
- 支持 MCP 协议接入外部数据源与工具

## 适用场景

- 为 Node.js 后端服务、worker、定时任务接入多家 LLM
- 构建带工具调用与结构化输出的 Agent 应用
- 在生产环境中做供应商无关的会话持久化与审计

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L9: **NodeLLM is a backend orchestration layer designed for building reliable, testable, and provider-agnostic AI system
> L45: - ✅ **A Backend Runtime**: Designed for workers, cron jobs, agents, and API servers.
> L11: Integrating multiple LLM providers often means juggling different SDKs, API styles, and update cycles. NodeLLM give

## 星数曲线

```mermaid
xychart-beta
    title "node-llm/node-llm 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-15", "2026-12-26"]
    y-axis "stars" 40 --> 43
    line [41, 42, 42]
```

2026-11-27 41 → 2026-12-26 42（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `5e3ce1a68e8d` · [字段定义](../../DATASET.md)*
