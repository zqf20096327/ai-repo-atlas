# ihabkhaled/ClawAI

⭐ 26 · TypeScript · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/ihabkhaled/ClawAI) · [官网](https://claw-ai.co) · 个人维护

**本地优先的多模型 AI 工作台：接入、路由与编排 LLM 服务**

本地优先的 AI 编排平台，通过安装脚本部署 Docker 微服务栈（前端、Chat、Connector、Routing、Memory、Auth 等 20+ 服务），将提示路由到 OpenAI、Anthropic、Gemini、DeepSeek、Ollama、llama.cpp 等 22 个提供方，含模态感知的 AUTO 路由与熔断器。面向个人（按量计费）与团队（用户/角色/用量管理），支持本地硬件运行、文件解析与生成、网页研究、模型对比实验室与可观测性。SSO 与团队共享计费尚未实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 22 个模型提供方接入，含模态与上下文感知的 AUTO 路由与共享熔断器
- 通过 Ollama、llama.cpp 与本地图像模型在自有硬件上运行整栈
- Orchestration labs：2–5 模型对比评分及 9 种编排实验室
- 微服务架构：服务间 HTTP/RabbitMQ 通信，每服务独立数据库

## 适用场景

- 自托管一个统一入口，在多个 LLM 提供方间自动路由请求
- 在自有硬件上以 Ollama/llama.cpp 本地运行 AI 工作台
- 团队场景下管理用户角色、额度与按用户的用量统计

## 场景标签

`模型网关` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L64: 10. **22 usable providers** — OpenAI, Anthropic, Gemini, DeepSeek, xAI, Ollama,
> L156: - **RabbitMQ** (topic exchange `claw.events`) for everything asynchronous. Examples:
> L185: claw/

## 星数曲线

```mermaid
xychart-beta
    title "ihabkhaled/ClawAI 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-25", "2026-12-26"]
    y-axis "stars" 23 --> 27
    line [24, 26, 26]
```

2026-11-27 24 → 2026-12-26 26（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `3b2de786eefc` · [字段定义](../../DATASET.md)*
