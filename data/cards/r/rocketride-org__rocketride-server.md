# rocketride-org/rocketride-server

⭐ 19,915 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/rocketride-org/rocketride-server) · [官网](https://rocketride.ai) · 组织维护

**面向企业的 C++ AI 编排运行时：构建、测试、部署 agent 流水线**

以 C++ 引擎为运行时、MIT 许可的开源 AI 元框架（meta-harness），覆盖构建、暂存、测试、发布与维护全周期。提供 IDE 内可视化画布编辑 .pipe（JSON）流水线，节点库含 LLM 接入、向量数据库、OCR、NER、PII 匿名化等，支持 CrewAI/LangChain/LlamaIndex 多 agent 工作流。可本地运行、Docker 部署、自托管或使用 RocketRide Cloud；内置 MCP 服务器供编码 agent 驱动。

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

- C++ 高吞吐运行时，节点均为 Python 可扩展
- 可视化画布编辑 JSON 流水线，带 token/延迟/调用树观测
- Python 与 TypeScript SDK 及内置 MCP 服务器
- 内置 CrewAI、LangChain、LlamaIndex、Deep Agents 支持

## 适用场景

- 在 IDE 里搭建并调试 RAG 或文档处理流水线
- 用自然语言通过编码 agent 构建和部署 agent 工作流
- 自托管引擎在自己的基础设施上运行 AI 流水线

## 场景标签

`Agent 框架` `多智能体` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L5:  RocketRide is an open source AI meta-harness with an enterprise-grade runtime built on C++, for companies and pro-b
> L14:  RocketRide gives you one place to compose, debug, observe, and deploy AI runtimes from the tools you already use: 
> L16:  Under the hood, RocketRide is an open source meta-harness spanning the full AI Development Lifecycle (AIDLC): buil

## 星数曲线

```mermaid
xychart-beta
    title "rocketride-org/rocketride-server 星数(近 26 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 17472 --> 20299
    line [17707, 20051, 20064, 20061, 20052, 20045, 20037, 20030, 20023, 20020, 20017, 20010, 20008, 20000, 19991, 19992, 19984, 19976, 19971, 19965, 19955, 19948, 19942, 19934, 19921, 19915]
```

2026-11-07 17,707 → 2026-12-07 19,915（+2,208）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `dfb0dd91aee9` · [字段定义](../../DATASET.md)*
