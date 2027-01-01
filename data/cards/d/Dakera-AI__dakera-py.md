# Dakera-AI/dakera-py

⭐ 10 · Python · NOASSERTION · 推送 2026-11-14 · [GitHub](https://github.com/Dakera-AI/dakera-py) · [官网](https://dakera.ai/docs) · 组织维护

**给 AI agent 提供记忆引擎的 Python SDK（自托管）**

Dakera AI 记忆引擎服务的 Python SDK：通过客户端调用自托管的记忆服务器，支持记忆的存储、召回、检索与删除，提供向量检索、BM25 全文检索、混合检索、知识图谱遍历与会话管理。服务端内置文本嵌入，无需外部嵌入 API；服务器以单一二进制或 Docker 部署，支持 Docker Compose/Kubernetes/Helm。SDK 同步与异步客户端功能对等，带类型标注、重试与限流处理，并可配合 LangChain 等框架使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 记忆存储/召回/搜索/遗忘，带重要性评分与反馈回路
- 向量检索、BM25、混合检索与知识图谱遍历
- 会话管理：自动整合、空闲超时、会话结束摘要
- GLiNER 实体抽取与服务端自动嵌入

## 适用场景

- 为 AI agent 添加长期记忆存储与召回
- 按项目或租户隔离的多命名空间记忆管理
- 将文档导入为 agent 的分块记忆并带溯源检索

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Python SDK for Dakera AI — the memory engine for AI agents
> L58: Works with **LangChain**, **LlamaIndex**, **CrewAI**, **AutoGen**, and any Python agent framework.
> L88: - **Agent Memory** — store, recall, search, and forget memories with importance scoring

## 星数曲线

```mermaid
xychart-beta
    title "Dakera-AI/dakera-py 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-30 10 → 2027-01-01 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `15439bad97a6` · [字段定义](../../DATASET.md)*
