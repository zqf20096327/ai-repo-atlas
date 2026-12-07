# ThalesGroup/fred

⭐ 78 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/ThalesGroup/fred) · [官网](https://fredk8.dev) · 组织维护

**企业级开源 AI Agent 平台：在私有数据与权限管控下部署运行团队 Agent**

由 Thales 开源的企业级 Agent 平台，面向数据不能外泄、需要身份认证、访问控制、审计与评测的受监管团队场景。结构上分为托管平台（控制平面、知识流后端、React 聊天前端、Kubernetes 部署）与开放的 Agent 模型（fred-sdk 编写 SDK、fred-runtime 运行时，可独立部署第三方 Agent pod 并向控制平面注册）。知识流负责文档摄取、向量化与检索，默认使用 SQLite 与 ChromDB 本地存储，Apache 2.0 许可，可离线气隙部署。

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

- 控制平面 + 知识流 + 前端平台与可独立部署的 Agent pod 架构
- fred-sdk/fred-runtime 支持团队自主发布 Agent pod 而不改核心
- 内置文档摄取、向量化与检索（pypdf/Docling 管线）
- 默认 SQLite + ChromDB 本地存储，支持气隙集群部署

## 适用场景

- 在合规要求下让团队基于内部文档使用 AI Agent
- 私有化部署带审计与访问控制的 Agent 平台
- 为团队开发并注册自研 Agent pod

## 场景标签

`Agent 框架` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L36: - **A hosted platform** — control plane, knowledge flow, chat frontend, auth, team access control, observability, a
> L48: |Libraries|`libs/fred-sdk`|Agent authoring SDK — ReAct and graph agents, tools, HITL, execution contracts|
> L10: Fred is an open-source platform for putting a **team** to work with AI agents on

## 星数曲线

```mermaid
xychart-beta
    title "ThalesGroup/fred 星数(近 9 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-16", "2026-11-21", "2026-11-26", "2026-12-04", "2026-12-05", "2026-12-07"]
    y-axis "stars" 70 --> 80
    line [71, 73, 74, 75, 76, 78, 79, 78, 78]
```

2026-11-07 71 → 2026-12-07 78（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `13bb519990aa` · [字段定义](../../DATASET.md)*
