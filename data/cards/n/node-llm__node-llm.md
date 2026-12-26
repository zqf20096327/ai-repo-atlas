# node-llm/node-llm

⭐ 42 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/node-llm/node-llm) · [官网](https://nodellm.dev) · 组织维护

**面向 Node.js 后端开发者的多供应商 LLM 统一接入运行时**

NodeLLM 定位为 Node.js 后端的 LLM 编排层，将 OpenAI、Anthropic、Gemini、DeepSeek、Bedrock、Ollama 等多家供应商的 1,000+ 模型整合为单一 API，供应商切换通过配置完成。提供工具调用自动执行、结构化输出（Zod）、流式处理、MCP 连接、会话持久化（@node-llm/orm）、VCR 式回放测试、熔断与日志脱敏等机制。通过 npm 安装，MIT 许可，TypeScript 实现。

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

- 统一 API 接入 1,000+ 模型，供应商切换仅改配置
- 工具一次定义，自动管理递归执行循环
- VCR 式录制回放测试与会话/指标持久化 ORM
- 支持 MCP 协议连接外部数据源与工具

## 适用场景

- 在 Node.js 后端服务中统一接入多家 LLM 供应商
- 构建需要工具调用与 RAG 的 Agent 应用
- 对 LLM 交互做录制回放的确定性测试
- 需要会话持久化、审计日志与熔断的生产系统

## 场景标签

`模型网关` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9: **NodeLLM is a backend orchestration layer designed for building reliable, testable, and provider-agnostic AI system
> L45: - ✅ **A Backend Runtime**: Designed for workers, cron jobs, agents, and API servers.
> L297: ## 📋 Supported Providers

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `15d102f8a104` · [字段定义](../../DATASET.md)*
