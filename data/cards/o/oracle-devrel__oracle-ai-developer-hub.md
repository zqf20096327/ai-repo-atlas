# oracle-devrel/oracle-ai-developer-hub

⭐ 4,528 · Jupyter Notebook · 推送 2027-01-01 · [GitHub](https://github.com/oracle-devrel/oracle-ai-developer-hub) · [官网](https://oracle-devrel.github.io/oracle-ai-developer-hub/) · 组织维护

**为开发者提供 Oracle 数据库上构建 RAG、Agent 与记忆的示例集**

Oracle 官方维护的可运行示例目录，自我定位为目录而非 SDK 或框架。内容涵盖参考应用、Jupyter notebook、动手工作坊和会议材料，演示在 Oracle AI Database（向量搜索、混合搜索、JSON Duality、Select AI）与 OCI Generative AI 上构建 RAG、AI agent 与 agent 记忆。快速启动路径仅依赖 Docker，数据库内置 ONNX 模型生成嵌入，本地运行无需注册或 API key；也可通过 Google Colab 连接 Always Free 自治数据库运行。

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

- 本地快速启动仅依赖 Docker，一条 docker compose 命令运行首个示例
- 数据库内 ONNX 模型生成嵌入，本地路径无需 API key
- Agent 记忆体系覆盖六种记忆类型，提供 OAMP（oracleagentmemory）包教程与基准测试
- 提供 LangChain/LangGraph/OpenAI Agents SDK/Claude Agent SDK 多框架示例

## 适用场景

- 我想构建第一个 RAG 应用，从可运行代码起步
- 我想给 agent 加持久记忆并跨会话恢复工作
- 我想在 Oracle 数据库上做向量与混合搜索
- 我想让编码 agent 按分步路径搭建一个项目

## 场景标签

`RAG` `Agent 记忆` `教程课程` · 领域:Agent 开发

## 证据(README 行号)

> L7: The Oracle AI Developer Hub is a catalogue of runnable examples, not an SDK or a framework. Every entry is self-cont
> L9: The examples show how to build retrieval-augmented generation (RAG), AI agents, and agent memory with Oracle AI Data
> L11: It is for developers and AI engineers who want working code to start from. If you are looking for a library rather 

## 星数曲线

```mermaid
xychart-beta
    title "oracle-devrel/oracle-ai-developer-hub 星数(近 19 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 4511 --> 4530
    line [4512, 4514, 4513, 4514, 4516, 4521, 4522, 4521, 4522, 4521, 4520, 4522, 4523, 4524, 4525, 4527, 4528, 4529, 4529]
```

2026-12-04 4,512 → 2027-01-02 4,529（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `722324a40b5e` · [字段定义](../../DATASET.md)*
