# node-llm/node-llm

⭐ 42 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/node-llm/node-llm) · [官网](https://nodellm.dev) · 组织维护

**Node.js 后端 LLM 运行时：统一 API 接入多提供商模型**

NodeLLM 是面向 Node.js 的后端 LLM 编排层，将 OpenAI、Anthropic、Gemini、DeepSeek、Bedrock、Ollama 等多个提供商的 1,000+ 模型整合为单一统一 API，通过配置而非代码重写切换提供商。定位为后端运行时（workers、cron、agents、API 服务器），提供工具自动执行循环、Zod 结构化输出、流式接口、图像生成与音频转录入口、VCR 式录制回放测试、ORM 持久化（@node-llm/orm）、中间件（审计/成本追踪/PII 脱敏）、熔断与重试，以及 MCP 协议接入。MIT 许可，以 npm 包分发。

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

- 统一 API 覆盖 1,000+ 模型，配置切换提供商无需重写代码
- 工具定义一次、自动管理递归执行循环，支持聊天与流式
- VCR 式录制回放的确定性测试与 NODELLM_DEBUG 调试日志
- @node-llm/orm 持久化会话、工具调用与延迟指标（Postgres/MySQL/SQLite）

## 适用场景

- 在 Node.js 后端构建多提供商 LLM 服务，避免绑定单一 SDK
- 为 cron/worker/API 服务接入聊天、工具调用与结构化输出
- 需要对 LLM 交互做录制回放测试与审计日志的生产系统
- 通过 Ollama 在本地推理环境运行同一套代码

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
    x-axis ["2026-11-23", "2026-12-15", "2026-12-22"]
    y-axis "stars" 40 --> 43
    line [41, 42, 42]
```

2026-11-23 41 → 2026-12-22 42（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `454ee338f216` · [字段定义](../../DATASET.md)*
