# oracle-devrel/oracle-ai-developer-hub

⭐ 4,529 · Jupyter Notebook · 推送 2026-12-31 · [GitHub](https://github.com/oracle-devrel/oracle-ai-developer-hub) · [官网](https://oracle-devrel.github.io/oracle-ai-developer-hub/) · 组织维护

**面向开发者的 Oracle AI Database RAG/Agent/记忆示例集**

Oracle 官方维护的可运行示例目录（非 SDK/框架），收录参考应用、Jupyter notebook、引导式 workshop 与会议幻灯片，内容覆盖 RAG、向量与混合检索、AI agent 及 agent 记忆，基于 Oracle AI Database 与 OCI Generative AI，并配合 LangChain/LangGraph、OpenAI Agents SDK、Claude Agent SDK 等框架。Quick start 仅需 Docker 一条命令即可在本地数据库上运行首个示例，数据库内嵌 ONNX 模型生成嵌入，无需注册或 API key；notebook 也可在 Google Colab 中连接 Autonomous AI Database 运行。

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

- 自包含的可运行示例：参考应用、notebook、workshop、会议 deck
- 本地 quick start 无需注册与 API key，数据库内 ONNX 模型生成嵌入
- Agent 记忆资源按概念→实现→完整示例组织，含六种记忆类型讲解
- 提供 LangGraph 状态持久化（OracleSaver/OracleStore）与 OAMP 记忆包示例

## 适用场景

- 从可运行代码起步构建基于 Oracle 数据库的 RAG 应用
- 为 LangGraph agent 添加持久化状态与长期记忆
- 按 step-by-step workshop 学习检索增强生成与 agent 记忆
- 让编码 agent 按分级 Build Path 脚手架项目

## 场景标签

`RAG` `Agent 记忆` `Agent 框架` `教程课程` · 领域:Agent 开发

## 证据(README 行号)

> L3: Reference applications, notebooks, and hands-on workshops for building RAG applications, AI agents, and agent memory
> L7: The Oracle AI Developer Hub is a catalogue of runnable examples, not an SDK or a framework. Every entry is self-cont
> L9: The examples show how to build retrieval-augmented generation (RAG), AI agents, and agent memory with Oracle AI Data

## 星数曲线

```mermaid
xychart-beta
    title "oracle-devrel/oracle-ai-developer-hub 星数(近 20 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 4507 --> 4531
    line [4509, 4512, 4514, 4513, 4514, 4516, 4521, 4522, 4521, 4522, 4521, 4520, 4522, 4523, 4524, 4525, 4527, 4528, 4529, 4529]
```

2026-12-03 4,509 → 2027-01-01 4,529（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `39e8c933a81a` · [字段定义](../../DATASET.md)*
