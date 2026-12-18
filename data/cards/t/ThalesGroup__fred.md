# ThalesGroup/fred

⭐ 77 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/ThalesGroup/fred) · [官网](https://fredk8.dev) · 组织维护

**企业自托管的多 agent 平台：私有数据上跑团队协作**

Fred 是一个开源平台，用于在自有环境内构建、部署和运行 AI agent 应用：包含控制面（团队、会话、agent 注册、访问控制）、知识流后端（文档摄取、向量化、检索）与 React 聊天前端，以及可独立部署的 agent pod（SDK + 运行时，支持 ReAct 与图 agent、HITL、SSE 流式与检查点）。数据默认本地存储于 SQLite 与 ChromaDB，支持从笔记本到气隙集群部署，面向有合规与审计要求的受监管场景。自带代码 Apache 2.0，无托管商业版。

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

- 三个平台应用 + 可独立部署的 agent pod 架构，pod 自注册到控制面
- fred-sdk 提供 ReAct/图 agent、工具、HITL 与执行契约的 agent 编写 SDK
- 文档摄取管线（pypdf/Docling/pypdfium2）与本地向量存储 ChromaDB
- 内置身份、访问控制、审计与评估机制

## 适用场景

- 在数据不能出内网的环境里给团队部署 agent 协作平台
- 用 fred-sdk 独立开发 agent pod 并接入平台运行
- 对文档语料做摄取、向量化与检索问答

## 场景标签

`Agent 框架` `多智能体` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L10: Fred is an open-source platform for putting a **team** to work with AI agents on
> L36: - **A hosted platform** — control plane, knowledge flow, chat frontend, auth, team access control, observability, a
> L48: |Libraries|`libs/fred-sdk`|Agent authoring SDK — ReAct and graph agents, tools, HITL, execution contracts|

## 星数曲线

```mermaid
xychart-beta
    title "ThalesGroup/fred 星数(近 7 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-26", "2026-12-04", "2026-12-05", "2026-12-16", "2026-12-18"]
    y-axis "stars" 74 --> 80
    line [75, 76, 78, 79, 78, 77, 77]
```

2026-11-19 75 → 2026-12-18 77（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `0aa3d3dd9fbf` · [字段定义](../../DATASET.md)*
