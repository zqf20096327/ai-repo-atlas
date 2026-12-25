# confluentinc/quickstart-streaming-agents

⭐ 98 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/confluentinc/quickstart-streaming-agents) · [官网](https://confluent.io/product/streaming-agents/) · 组织维护

**在 Confluent Cloud 上构建实时 AI Agent 的四实验教程**

Confluent 官方的 Streaming Agents 快速上手仓库，以四个 hands-on lab 形式演示在 Confluent Cloud 的 Flink 与 Kafka 上构建、部署事件驱动 AI Agent：包括 MCP 工具调用比价下单、基于内置 Flink 文档块的 RAG、异常检测加向量搜索的运力调度、以及灾害理赔筛选。部署通过 Terraform 自动化创建 Confluent Cloud 资源，以 uv 运行 deploy/destroy 命令，需注册 Confluent Cloud 账号并安装 CLI、Terraform、uv、Python 等前置工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四个 lab：MCP 工具调用、RAG、异常检测 + Agent 调度、理赔筛选
- uv run deploy 一条命令部署实验环境（Terraform 自动建资源）
- uv run destroy 一键销毁全部已部署资源
- lab 内含向量搜索、嵌入与 LLM 推理等 Flink AI 功能用法

## 适用场景

- 学习在 Kafka/Flink 流上编排事件驱动 AI Agent
- 体验 Flink 上 MCP 工具调用与 RAG 的搭建流程
- 培训场景下给学员快速分发可部署的实验环境

## 场景标签

`RAG` `教程课程` · 领域:知识与检索

## 证据(README 行号)

> L9: Build real-time AI agents with Confluent Cloud Streaming Agents across four hands-on labs.
> L52:  Lab

## 星数曲线

```mermaid
xychart-beta
    title "confluentinc/quickstart-streaming-agents 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-12", "2026-12-24", "2026-12-25"]
    y-axis "stars" 90 --> 99
    line [91, 97, 98, 98]
```

2026-11-26 91 → 2026-12-25 98（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `26053d3d822f` · [字段定义](../../DATASET.md)*
