# rocketride-org/rocketride-server

⭐ 19,763 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/rocketride-org/rocketride-server) · [官网](https://rocketride.ai) · 组织维护

**C++ 运行时的 AI agent 编排引擎：构建、调试、部署生产级流水线**

RocketRide 是一个开源 AI meta-harness，覆盖 AI 开发生命周期的构建、暂存、测试、发布与维护。核心是 C++ 引擎进程，用户以 .pipe JSON 文件定义 agent 与流水线节点，通过 MCP 供编码 agent 调用、CLI、Python/TypeScript SDK 或 IDE 扩展（VS Code）驱动。节点库含 LLM 提供商、向量数据库、OCR、NER、PII 匿名化、分块等，Python 可扩展；内置 CrewAI、LangChain、LlamaIndex 多 agent 支持，提供可视化 Rocket Builder、token 用量与延迟观测。可自托管（Docker/源码）或用其云服务。限制：agent 尚不支持引擎停止后恢复或人工暂停；单次单模型调用无需引擎。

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

- C++ 引擎运行时，支持 Docker/本地/云三种部署
- .pipe JSON 流水线 + IDE 可视化 builder + 实时观测（token、延迟）
- 内置 MCP server，Claude Code/Cursor 等编码 agent 可自然语言操作
- 节点库覆盖 LLM、向量库、OCR、NER、PII 匿名化，Python 可扩展

## 适用场景

- 为多步骤 agent 流水线搭建可观测的生产运行时
- 用编码 agent 通过 MCP 以自然语言构建和部署 AI 流水线
- 文档 RAG 与 PII 匿名化等数据处理流水线
- 团队以版本可控的 .pipe 文件协作维护 agent 工作流

## 场景标签

`Agent 框架` `LLM 可观测性` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L5:  RocketRide is an open source AI meta-harness with an enterprise-grade runtime built on C++, for companies and pro-b
> L14:  RocketRide gives you one place to build, run, debug and deploy AI agents from the tools you already use: your codi
> L16:  Under the hood, RocketRide is an open source meta-harness spanning the full AI Development Lifecycle (AIDLC): buil
> L64: |**Agents, MCP, CLI and SDKs**|`agent_rocketride` (experimental) plans, calls tools and calls other agents. Your co

## 星数曲线

```mermaid
xychart-beta
    title "rocketride-org/rocketride-server 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 19746 --> 19959
    line [19942, 19934, 19921, 19915, 19904, 19898, 19892, 19886, 19880, 19873, 19865, 19862, 19845, 19843, 19835, 19830, 19822, 19811, 19804, 19803, 19801, 19794, 19781, 19772, 19768, 19763, 19763]
```

2026-12-04 19,942 → 2027-01-02 19,763（-179）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `1706f61cb5dc` · [字段定义](../../DATASET.md)*
