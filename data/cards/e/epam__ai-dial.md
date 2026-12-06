# epam/ai-dial

⭐ 151 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/epam/ai-dial) · [官网](https://docs.dialx.ai/) · 组织维护

**EPAM 开源企业级 AI 平台 DIAL 的官方文档仓库**

本仓库是 DIAL 平台文档（docs.dialx.ai）的源码，用 Docusaurus 构建，并含示例应用与适配器教程成品。DIAL 本体由多个仓库组成：核心组件 DIAL Core 是 API 网关，提供 OpenAI 兼容的 Unified API，统一管理访问控制、成本限额与可观测性；外围包括面向终端用户的 DIAL Chat、管理控制台 DIAL Admin、各模型供应商的适配器、Python/TypeScript SDK、RAG 应用、拦截器与分析组件。本地体验可经 Docker samples 运行，无需 API key；生产部署提供 Helm charts。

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

- DIAL Core 暴露单一 OpenAI 兼容 Unified API，接入任意供应商的模型与嵌入模型
- 按供应商提供模型适配器（OpenAI/Bedrock/Vertex AI/Anthropic）
- 提供 Python 与 TypeScript SDK、RAG 评测库及拦截器框架
- Helm charts 支持 Kubernetes 部署，含 AWS/Azure/GCP 示例

## 适用场景

- 企业内统一接入多家模型供应商并集中管理访问控制与成本
- 为组织部署自托管的聊天与 agent 平台
- 基于 DIAL SDK 构建应用、agent 或自定义适配器
- 本地用 Docker 起一套含小型开源模型的完整环境做开发调试

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L18: **DIAL** (Deterministic Integrator of Applications and Language Models) is an open-source, enterprise-grade AI plat
> L61: |DIAL Core|The central and only required component. An API gateway that exposes the Unified API to models, applicat
> L110: |DIAL Helm|Helm charts to deploy DIAL to Kubernetes, with examples for AWS, Azure, and GCP. Stable DIAL releases a

## 星数曲线

```mermaid
xychart-beta
    title "epam/ai-dial 星数(近 6 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-19", "2026-11-25", "2026-12-06"]
    y-axis "stars" 145 --> 152
    line [146, 147, 149, 150, 151, 151]
```

2026-11-06 146 → 2026-12-06 151（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `bc3132ce47f3` · [字段定义](../../DATASET.md)*
