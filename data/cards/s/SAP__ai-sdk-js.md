# SAP/ai-sdk-js

⭐ 134 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/SAP/ai-sdk-js) · 组织维护

**面向 SAP AI Core 与生成式 AI Hub 的官方 JavaScript/TypeScript SDK**

SAP 官方发布的 SDK，供开发者在业务应用中接入 SAP AI Core、SAP Generative AI Hub 与 Orchestration 服务。以 pnpm 管理的 monorepo 形式发布多个 npm 包：ai-api 管理场景与工作流（数据预处理、模型训练管道、批量推理、推理端点部署、自定义 Docker registry 与对象存储注册）、foundation-models 接入基础模型（支持流式补全、模板、数据脱敏、内容过滤）、orchestration 接入编排能力，另有 LangChain 客户端、文档 grounding、prompt registry 包。依赖 SAP AI Core 实例方可使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 官方 SDK，覆盖 SAP AI Core、Generative AI Hub 与 Orchestration 服务
- ai-api 包支持训练管道、批量推理与推理端点部署管理
- 提供 LangChain 模型客户端包 @sap-ai-sdk/langchain
- 支持模板、grounding、数据脱敏、内容过滤等生成式 AI 能力

## 适用场景

- 在 SAP 业务应用中集成聊天补全等生成式 AI 功能
- 通过 SDK 管理 SAP AI Core 的训练管道与推理端点
- 用 LangChain 客户端调用 SAP Generative AI Hub 的基础模型
- 接入文档 grounding 与 prompt registry 管理检索与提示词

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L6: SAP Cloud SDK for AI is the official Software Development Kit (SDK) for **SAP AI Core**, **SAP Generative AI Hub**, 
> L11: Integrate chat completion into your business applications with SAP Cloud SDK for AI.
> L52: This package provides LangChain model clients, built on top of the foundation model clients of the SAP Cloud SDK fo

## 星数曲线

```mermaid
xychart-beta
    title "SAP/ai-sdk-js 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-12-03", "2026-12-16", "2026-12-22", "2026-12-23"]
    y-axis "stars" 130 --> 135
    line [131, 132, 133, 134, 134]
```

2026-11-24 131 → 2026-12-23 134（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `84b01ba33586` · [字段定义](../../DATASET.md)*
