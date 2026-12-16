# rocketride-org/rocketride-server

⭐ 19,865 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/rocketride-org/rocketride-server) · [官网](https://rocketride.ai) · 组织维护

**C++ 运行时的开源 agent 编排引擎：构建、测试、部署生产级 agent**

自称为开源 AI meta-harness，覆盖 AI 开发生命周期：构建、暂存、测试、发布、维护。以 .pipe（JSON）文件定义 agent 管线，由 C++ 引擎进程运行；提供 VS Code/IDE 扩展的可视化画布、MCP 服务器、CLI 与 Python/TypeScript SDK 四种接入方式。内置节点库覆盖 LLM provider、向量/图/SQL 数据库、OCR、NER、PII 匿名化、chunking 等，节点可 Python 扩展。支持 Docker/本地自托管或其 Cloud 部署；MIT 许可，无企业付费版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.7 天,年发版 59,75 位贡献者
- 涨星:近 1 天 **-6**(自 20261016 起算)
- 安装:npm 包 `rocketride` 月下载 512
- 平台:— · 协议:MCP

## 能力要点

- .pipe JSON 管线格式，可在 IDE 画布、CLI、SDK、MCP 中运行
- 内置 CrewAI、LangChain、LlamaIndex、Deep Agents 多 agent 工作流支持
- C++ 引擎进程独立运行，自管理 Python/Java/Tika 等节点依赖
- 实时可观测性跟踪 token 用量、LLM 调用与延迟

## 适用场景

- 用 .pipe 文件编排带记忆与工具的多 agent 工作流
- 在编码 agent（Claude Code/Cursor）里通过 MCP 用自然语言构建并部署管线
- 对文档做 RAG 问答，本地运行 Qdrant 与 LLM
- 搭建支持工单自动分派到专科 agent 的管线

## 场景标签

`Agent 框架` `LLM 可观测性` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L14:  RocketRide gives you one place to build, run, debug and deploy AI agents, alone or as multi-agent systems, from th
> L16:  Under the hood, RocketRide is an open source meta-harness spanning the full AI Development Lifecycle (AIDLC): buil
> L66: |**Multi-Agent Workflows**|Built-in CrewAI, LangChain, LlamaIndex and Deep Agents support. Chain agents and manage 

## 星数曲线

```mermaid
xychart-beta
    title "rocketride-org/rocketride-server 星数(近 25 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 19850 --> 20038
    line [20023, 20020, 20017, 20010, 20008, 20000, 19991, 19992, 19984, 19976, 19971, 19965, 19955, 19948, 19942, 19934, 19921, 19915, 19904, 19898, 19892, 19886, 19880, 19873, 19865]
```

2026-11-17 20,023 → 2026-12-16 19,865（-158）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `17ac37db7983` · [字段定义](../../DATASET.md)*
