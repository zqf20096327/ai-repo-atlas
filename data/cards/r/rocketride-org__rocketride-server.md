# rocketride-org/rocketride-server

⭐ 19,804 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/rocketride-org/rocketride-server) · [官网](https://rocketride.ai) · 组织维护

**构建、测试、部署生产级 AI Agent 的开源编排运行时平台**

RocketRide 以 MIT 许可开源的 AI 元编排框架（meta-harness），覆盖构建、暂存、测试、发布与维护的开发全流程。核心机制：以 JSON 格式的 .pipe 文件定义 Agent 流水线，节点可连线组成单/多 Agent 工作流；引擎为独立进程，可本地、Docker 或 RocketRide Cloud 运行，通过内置 MCP 服务器接受 Claude Code、Cursor 等编码 Agent 操作，并提供 Python/TypeScript SDK、CLI 与 IDE 扩展。节点库包含模型提供方、向量数据库、OCR、NER、PII 匿名化等，可用 Python 扩展。README 说明部分 Agent 能力尚不支持引擎停止后恢复或人工暂停。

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

- 以可移植的 .pipe JSON 文件定义 Agent 与多 Agent 工作流，可版本控制与共享
- 内置 MCP 服务器，编码 Agent（Claude Code/Cursor）经自然语言构建与部署流水线
- C++ 引擎独立进程运行，支持本地、Docker 自托管或 RocketRide Cloud
- 节点库覆盖 LLM 提供方、向量数据库、OCR、NER、PII 匿名化、分块策略，支持 Python 扩展

## 适用场景

- 用 .pipe 模板快速搭建带记忆与工具的 Agent 并从 Python/TS 代码调用
- 在 IDE 可视化画布上编排多 Agent 工作流并追踪 token 用量与延迟
- 本地模型跑文档处理流水线，对 PDF/图片做 PII 匿名化
- 搭建对文档进行语义检索问答的 RAG 流水线（配 Qdrant）

## 场景标签

`Agent 框架` `多智能体` `RAG` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L14:  RocketRide gives you one place to build, run, debug and deploy AI agents, alone or as multi-agent systems, from th
> L16:  Under the hood, RocketRide is an open source meta-harness spanning the full AI Development Lifecycle (AIDLC): buil

## 星数曲线

```mermaid
xychart-beta
    title "rocketride-org/rocketride-server 星数(近 26 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 19786 --> 20010
    line [19992, 19984, 19976, 19971, 19965, 19955, 19948, 19942, 19934, 19921, 19915, 19904, 19898, 19892, 19886, 19880, 19873, 19865, 19862, 19845, 19843, 19835, 19830, 19822, 19811, 19804]
```

2026-11-25 19,992 → 2026-12-24 19,804（-188）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `56439fba2fc3` · [字段定义](../../DATASET.md)*
