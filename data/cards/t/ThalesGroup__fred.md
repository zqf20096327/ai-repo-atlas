# ThalesGroup/fred

⭐ 78 · Python · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/ThalesGroup/fred) · [官网](https://fredk8.dev) · 组织维护

**企业内部部署 AI agent 平台：团队在自己的数据上运行受治理的智能体**

Fred 是一个开源平台，用于在组织自有文档上部署和运营 AI agent，包含控制平面（团队/会话/agent 注册）、知识流后端（文档摄取、向量化、检索）和 React 聊天前端，以及可独立部署的 agent pod（SDK + 运行时，支持 ReAct 与图 agent、HITL、执行契约）。面向数据不能外泄、需要身份认证、访问控制、审计与评估的受监管团队场景。默认本地 SQLite + ChromDB 存储，模型需通过 OpenAI/Ollama/Azure 等外部 API 接入；本体验证为 mock，原生模式仅支持 Unix 系统。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三层平台应用 + 可独立部署的 agent pod（fred-sdk/fred-runtime）
- 文档摄取管线：pypdf/Docling/pypdfium2，PPTX 经 LibreOffice 转换
- 身份认证、访问控制、审计与评估内置于平台
- 模型配置通过 profiles 声明 provider/模型/参数，支持 per-agent 覆盖

## 适用场景

- 在隔离（air-gapped）集群内部署团队 AI 助手
- 为受监管行业的团队搭建带权限与审计的 agent 平台
- 用 fred-sdk 开发并注册自己的 agent pod

## 场景标签

`Agent 框架` `AI 助手` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L10: Fred is an open-source platform for putting a **team** to work with AI agents on
> L36: - **A hosted platform** — control plane, knowledge flow, chat frontend, auth, team access control, observability, a
> L48: |Libraries|`libs/fred-sdk`|Agent authoring SDK — ReAct and graph agents, tools, HITL, execution contracts|

## 星数曲线

```mermaid
xychart-beta
    title "ThalesGroup/fred 星数(近 10 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-16", "2026-11-21", "2026-11-26", "2026-11-30"]
    y-axis "stars" 70 --> 79
    line [71, 72, 73, 71, 73, 74, 75, 76, 78, 78]
```

2026-10-28 71 → 2026-11-30 78（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `eae9dce08f3d` · [字段定义](../../DATASET.md)*
