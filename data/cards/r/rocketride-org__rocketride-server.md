# rocketride-org/rocketride-server

⭐ 19,843 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/rocketride-org/rocketride-server) · [官网](https://rocketride.ai) · 组织维护

**给企业与开发者的开源 AI agent 编排运行时与流水线框架**

RocketRide 是一个开源 AI meta-harness，覆盖构建、暂存、测试、发布与维护的完整 AI 开发生命周期。核心机制是以 `.pipe` JSON 文件定义流水线，将 agent、模型、向量/图/SQL 数据库、OCR、NER 等节点连接成可运行流程，运行在 C++ 引擎进程之上，可通过 IDE 扩展、MCP 编码代理、CLI 或 Python/TypeScript SDK 驱动。MIT 许可，可自托管（Docker/独立进程）或部署到官方云；agent 暂不支持引擎停止后恢复或人工暂停。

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

- `.pipe` JSON 流水线文件，可版本控制、可移植到本地/自托管/云
- 内置 MCP server，可由 Claude Code、Cursor 等编码代理以自然语言构建与运行流水线
- 节点库含 LLM 提供商、向量数据库、OCR、NER、PII 匿名化等，可用 Python 扩展
- 多 agent 工作流内置 CrewAI、LangChain、LlamaIndex、Deep Agents 支持

## 适用场景

- 用可视画布和 .pipe 文件构建并部署多 agent 工作流
- 在编码代理里通过 MCP 让 AI 助手搭建和调试流水线
- 搭建对文档做 RAG 问答或 PII 匿名化的流水线
- 将流水线以 SDK 调用形式嵌入 Python/TypeScript 应用

## 场景标签

`Agent 框架` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L14:  RocketRide gives you one place to build, run, debug and deploy AI agents, alone or as multi-agent systems, from th
> L16:  Under the hood, RocketRide is an open source meta-harness spanning the full AI Development Lifecycle (AIDLC): buil
> L66: |**Multi-Agent Workflows**|Built-in CrewAI, LangChain, LlamaIndex and Deep Agents support. Chain agents and manage 

## 星数曲线

```mermaid
xychart-beta
    title "rocketride-org/rocketride-server 星数(近 25 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 19828 --> 20034
    line [20017, 20010, 20008, 20000, 19991, 19992, 19984, 19976, 19971, 19965, 19955, 19948, 19942, 19934, 19921, 19915, 19904, 19898, 19892, 19886, 19880, 19873, 19865, 19862, 19845]
```

2026-11-19 20,017 → 2026-12-18 19,845（-172）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `5b5e28df262a` · [字段定义](../../DATASET.md)*
