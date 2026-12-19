# ThalesGroup/fred

⭐ 77 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/ThalesGroup/fred) · [官网](https://fredk8.dev) · 组织维护

**企业在自有数据与内网环境中构建、部署和运营 AI Agent 的平台**

开源 Agent 平台，面向需要在本地或隔离环境运行 AI 的团队：由控制平面、知识流后端（文档摄取/向量化/检索）、React 聊天前端与可独立部署的 Agent pod 组成，提供身份、访问控制、审计与评测能力。通过 fred-sdk 与 fred-runtime 开发 ReAct/图 Agent，模型经 profiles 目录配置，支持 OpenAI、Azure、私有 Ollama 接入。默认 SQLite 与 ChromaDB 本地存储，开发模式认证为 mock，代码 Apache 2.0。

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

- 控制平面 + 知识流后端 + 前端 + Agent pod 的平台分层结构
- fred-sdk/fred-runtime 支持独立开发部署 Agent pod
- 支持 OpenAI API、Azure 端点与私有 Ollama 服务器
- Dev Container 或本地启动，默认本地 SQLite 与 ChromaDB 存储

## 适用场景

- 在合规/隔离环境让团队基于自有文档使用 AI Agent
- 企业部署带身份与访问控制的 Agent 平台
- 用 SDK 开发独立 Agent pod 并注册到平台运行

## 场景标签

`Agent 框架` `RAG` `聊天机器人` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L10: Fred is an open-source platform for putting a **team** to work with AI agents on
> L36: - **A hosted platform** — control plane, knowledge flow, chat frontend, auth, team access control, observability, a
> L48: |Libraries|`libs/fred-sdk`|Agent authoring SDK — ReAct and graph agents, tools, HITL, execution contracts|

## 星数曲线

```mermaid
xychart-beta
    title "ThalesGroup/fred 星数(近 7 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-26", "2026-12-04", "2026-12-05", "2026-12-16", "2026-12-19"]
    y-axis "stars" 74 --> 80
    line [75, 76, 78, 79, 78, 77, 77]
```

2026-11-20 75 → 2026-12-19 77（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e0732510704b` · [字段定义](../../DATASET.md)*
