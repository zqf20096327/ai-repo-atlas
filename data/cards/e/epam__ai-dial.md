# epam/ai-dial

⭐ 155 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/epam/ai-dial) · [官网](https://docs.dialx.ai/) · 组织维护

**EPAM 开源企业级 AI 平台 DIAL 的文档仓库**

本仓库是 DIAL（文档站点 docs.dialx.ai）的文档源码，用 Docusaurus 构建，并附带示例应用与适配器/拦截器教程成品。DIAL 平台以 DIAL Core 为唯一必需组件，通过单一 OpenAI 兼容 Unified API 接入各厂商语言与嵌入模型，统一管理访问控制、用量与成本限制及可观测性；配套 DIAL Chat（终端用户界面）、DIAL Admin（管理控制台）、各厂商模型适配器，以及 SDK、分析、RAG 应用等组件。可使用托管版免安装试用，或按 Platform Samples 用 Docker 在本地运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- DIAL Core 提供单一 OpenAI 兼容 Unified API 网关，统一鉴权、访问控制与限流
- 为 AWS Bedrock、Azure OpenAI、Vertex AI、Anthropic 等提供模型适配器
- 组件涵盖 Chat 前端、Admin 控制台、Analytics、SDK（Python/TypeScript）、RAG 应用与 MCP 服务器
- Platform Samples 提供 Docker 本地部署，含小型开源模型，无需 API key

## 适用场景

- 企业统一接入多家模型供应商并集中管控访问与成本
- 为组织部署带管理后台的 AI 网关与聊天界面
- 在 DIAL 上构建应用、agent 或拦截器/适配器扩展

## 场景标签

`模型网关` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L18: **DIAL** (Deterministic Integrator of Applications and Language Models) is an open-source, enterprise-grade AI plat
> L28: - **Run DIAL on your own computer:** follow DIAL Platform Samples. Its setups start DIAL Chat, DIAL Admin, and DIAL
> L61: |DIAL Core|The central and only required component. An API gateway that exposes the Unified API to models, applicat

## 星数曲线

```mermaid
xychart-beta
    title "epam/ai-dial 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-15", "2026-12-18", "2026-12-23", "2026-12-30", "2027-01-01"]
    y-axis "stars" 150 --> 156
    line [151, 152, 153, 154, 155, 155]
```

2026-12-03 151 → 2027-01-01 155（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `b20a848d7ec1` · [字段定义](../../DATASET.md)*
