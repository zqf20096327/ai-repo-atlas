# confluentinc/quickstart-streaming-agents

⭐ 97 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/confluentinc/quickstart-streaming-agents) · [官网](https://confluent.io/product/streaming-agents/) · 组织维护

**在 Confluent Cloud 上构建部署事件驱动流式 Agent 的快速上手教程**

Confluent 官方快速上手仓库，包含四个动手实验：MCP 工具调用的价格匹配 Agent、向量检索 RAG 管道模板、船队管理综合演示、保险理赔实时欺诈检测。默认部署使用 Confluent 托管模型推理（无需 LLM 密钥），可改用自有 AWS Bedrock 或 Azure OpenAI 密钥。依赖 Confluent Cloud 账号、CLI、Terraform、uv、Docker 等工具，通过 uv run deploy 一键部署，uv run destroy 清理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 四个动手实验覆盖 MCP 工具调用、RAG、异常检测
- 默认使用 Confluent 托管模型推理，无需 LLM 密钥
- uv run deploy 一键部署并自动填充凭证
- 提供架构图与演示视频

## 适用场景

- 学习在 Flink/Kafka 上构建实时 AI Agent
- 搭建向量检索 RAG 管道模板并接入自有文档
- 参考保险理赔欺诈检测的实时架构

## 场景标签

`RAG` `教程课程` · 领域:知识与检索

## 证据(README 行号)

> L9: Build real-time AI agents with Confluent Cloud Streaming Agents. This quickstart includes three hands-on labs:
> L31: - **LLM Provider:** None by default — `uv run deploy` uses CSP Hosted model inference (Confluent-hosted, no LLM key

## 星数曲线

```mermaid
xychart-beta
    title "confluentinc/quickstart-streaming-agents 星数(近 3 点)"
    x-axis ["2026-11-18", "2026-12-12", "2026-12-17"]
    y-axis "stars" 90 --> 98
    line [91, 97, 97]
```

2026-11-18 91 → 2026-12-17 97（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `b17ad102dad4` · [字段定义](../../DATASET.md)*
