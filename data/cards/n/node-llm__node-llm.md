# node-llm/node-llm

⭐ 41 · TypeScript · MIT · 推送 2026-11-25 · [GitHub](https://github.com/node-llm/node-llm) · [官网](https://nodellm.dev) · 组织维护

**Node.js 后端 LLM 运行时：统一 API 接入多家模型提供商**

面向 Node.js 后端场景的 LLM 编排基础设施层：将 OpenAI、Anthropic、Gemini、DeepSeek、Bedrock、Ollama 等多个提供商的接入标准化为单一 API，覆盖 1,000+ 模型，提供商切换通过配置完成。能力包括统一聊天、流式与工具调用、结构化输出、图像生成、音频转录、MCP 连接、持久化 ORM、VCR 式录制回放测试、重试与熔断等生产机制。面向构建 worker、定时任务、agent 与 API 服务器的后端开发者，明确声明不做前端流式 UI 库。npm 安装，MIT 许可。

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

- 单一统一 API 接入 1,000+ 模型，提供商经配置切换
- 自动执行工具调用循环与 MCP 协议连接
- 会话持久化 ORM、录制回放测试、熔断与审计日志
- 支持视觉文件输入、结构化输出、图像生成与音频转录

## 适用场景

- 在 Node.js 后端服务中统一接入多家 LLM 提供商
- 为 agent 或 API 服务器搭建带持久化与遥测的 LLM 运行层
- 通过录制回放对 LLM 交互做确定性测试
- 用配置切换模型提供商而无需重写业务代码

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L9: **NodeLLM is a backend orchestration layer designed for building reliable, testable, and provider-agnostic AI system
> L11: Integrating multiple LLM providers often means juggling different SDKs, API styles, and update cycles. NodeLLM give
> L44: - ✅ **A Backend Runtime**: Designed for workers, cron jobs, agents, and API servers.

## 星数曲线

```mermaid
xychart-beta
    title "node-llm/node-llm 星数(近 5 点)"
    x-axis ["2026-10-30", "2026-11-01", "2026-11-06", "2026-11-08", "2026-12-02"]
    y-axis "stars" 39 --> 42
    line [40, 41, 40, 41, 41]
```

2026-10-30 40 → 2026-12-02 41（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `989a8e8d0444` · [字段定义](../../DATASET.md)*
