# oracle-devrel/oracle-ai-developer-hub

⭐ 4,528 · Jupyter Notebook · 推送 2026-12-29 · [GitHub](https://github.com/oracle-devrel/oracle-ai-developer-hub) · [官网](https://oracle-devrel.github.io/oracle-ai-developer-hub/) · 组织维护

**开发者在 Oracle AI 数据库上构建 RAG/Agent/记忆的示例集**

Oracle 官方维护的示例目录仓库，自称是可运行示例的 catalogue 而非 SDK 或框架。收录参考应用、Jupyter notebook、引导式 workshop 与会议讲稿，演示如何在 Oracle AI Database（向量搜索、混合搜索、Select AI）与 OCI Generative AI 上构建 RAG、AI agent 与 agent 记忆，并配合 LangChain、LangGraph、OpenAI Agents SDK、Claude Agent SDK。快速启动路径仅需 Docker，数据库内置 ONNX 模型生成嵌入，本地运行无需 API key；notebook 亦可在 Google Colab 连接云端 Autonomous AI Database 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自包含示例集合：参考应用、notebook、workshop、讲稿四类资源
- 快速启动仅需 Docker，数据库内嵌 ONNX 模型生成嵌入，无需 API key
- Agent 记忆方案对照表：langgraph-oracledb、langchain-oracledb、oracleagentmemory、mem0ai
- notebook 可在 Google Colab 连接 Always Free 云数据库免安装运行

## 适用场景

- 从零构建第一个基于 Oracle AI Vector Search 的 RAG 应用
- 为 agent 添加持久化记忆并跨会话恢复状态
- 按入门/进阶路径系统学习从信息检索到 RAG 到 agent 的流程

## 场景标签

`Agent 记忆` `RAG` `教程课程` · 领域:Agent 开发

## 证据(README 行号)

> L7: The Oracle AI Developer Hub is a catalogue of runnable examples, not an SDK or a framework. Every entry is self-cont
> L9: The examples show how to build retrieval-augmented generation (RAG), AI agents, and agent memory with Oracle AI Data
> L11: It is for developers and AI engineers who want working code to start from. If you are looking for a library rather 

## 星数曲线

```mermaid
xychart-beta
    title "oracle-devrel/oracle-ai-developer-hub 星数(近 21 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-26", "2026-12-28", "2026-12-30"]
    y-axis "stars" 4495 --> 4531
    line [4499, 4498, 4509, 4512, 4514, 4513, 4514, 4516, 4521, 4522, 4521, 4522, 4521, 4520, 4522, 4523, 4524, 4525, 4527, 4528, 4528]
```

2026-12-01 4,499 → 2026-12-30 4,528（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `f748d138c48b` · [字段定义](../../DATASET.md)*
