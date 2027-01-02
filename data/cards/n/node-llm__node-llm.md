# node-llm/node-llm

⭐ 42 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/node-llm/node-llm) · [官网](https://nodellm.dev) · 组织维护

**Node.js 后端优先的 LLM 编排 SDK：统一接入多家模型供应商**

面向 Node.js 后端的 LLM 运行时与基础设施层，将 OpenAI、Anthropic、Gemini、DeepSeek、Bedrock、Ollama 等供应商的接入标准化为单一 API，覆盖 1,000+ 模型。提供流式与工具调用的统一契约、Zod 结构化输出、MCP 连接、会话压缩、推理模型控制、VCR 式录放测试，以及超时、模型回退、重试、PII 掩码与审计等生产保障；配套 @node-llm/orm 持久化聊天记录与调用指标。定位为后端 worker、定时任务、Agent 与 API 服务使用，明确区别于前端流式 SDK。通过 npm 安装。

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

- 单一 API 覆盖多家供应商的 1,000+ 模型，配置切换不改代码
- 工具调用自动递归执行，流式与工具组合各供应商行为一致
- Zod 结构化输出、MCP 连接、会话压缩与 Web 搜索引用
- VCR 式录放测试、超时/成本上限、模型回退与审计中间件

## 适用场景

- 在后端服务中统一接入多家 LLM 供应商并按配置切换
- 构建带工具调用与 RAG 的生产级 Agent 或聊天机器人
- 需要将对话、工具执行与延迟指标落库的应用
- 对 LLM 调用做可复现测试与成本/PII 治理

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: **The Provider-Agnostic LLM Runtime for Node.js.**
> L9: **NodeLLM is a backend orchestration layer designed for building reliable, testable, and provider-agnostic AI system
> L45: - ✅ **A Backend Runtime**: Designed for workers, cron jobs, agents, and API servers.

## 星数曲线

```mermaid
xychart-beta
    title "node-llm/node-llm 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-15", "2027-01-02"]
    y-axis "stars" 40 --> 43
    line [41, 42, 42]
```

2026-12-04 41 → 2027-01-02 42（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `0a6cc6dd6878` · [字段定义](../../DATASET.md)*
