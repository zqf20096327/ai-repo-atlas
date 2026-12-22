# Anton2025-11-06/DRAGON-AI

⭐ 201 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/Anton2025-11-06/DRAGON-AI) · 个人维护 · 中文 README

**企业开源 Agent 平台：构建、部署、管理 AI 应用**

面向企业内多人环境的 AI 应用平台，将模型网关、知识库 RAG、知识图谱、工作流编排、ReAct 智能体（Harness）与 RBAC 权限治理收进同一工作区。技术栈为 Python 3.11 + FastAPI 全异步后端、Vue 3 前端，依赖 MySQL/Redis/Nacos/Elasticsearch/Neo4j；arq 分片队列支撑 workflow/ragflow/graphflow/harness 四条独立流水线。部署需六个后端服务加四条 worker，提供 Docker compose 一键启动；数据集/训练等模块仍在规划中不可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容模型网关，12 类模型能力 × 3 家供应商（OpenAI 兼容/通义千问/智谱）
- 21 类节点的可视化工作流编排，含人工审批与 submit 执行契约
- RAG 混合检索（BM25 + dense kNN）+ Neo4j 图谱流水线 + RAGAS 评测
- AgentScope ReAct 智能体，每用户独立云沙箱与持久化工作区

## 适用场景

- 企业内部搭建多供应商模型统一接入的模型网关
- 为业务文档搭建带图谱增强与评测的知识库问答
- 用可视化工作流编排需要人工审批环节的任务
- 给智能体配置沙箱执行任务并在线预览交付物

## 场景标签

`模型网关` `工作流自动化` `RAG` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L12: > 把 **模型网关、知识库 RAG、知识图谱、工作流编排、深度探索智能体（Harness）与企业级 RBAC** 收进同一个工作区，数据、模型与权限都由你自己掌握。
> L35: - **OpenAI 兼容统一入口** `POST /api/model`：api-key 鉴权 → 模型一致性校验 → QPS + 日限额 → 厂商直连 → 流式 SSE / 非流式 JSON。
> L39: ### 3. 工作流 / 智能体编排

## 星数曲线

```mermaid
xychart-beta
    title "Anton2025-11-06/DRAGON-AI 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-12-07", "2026-12-16", "2026-12-20", "2026-12-22"]
    y-axis "stars" 200 --> 214
    line [212, 213, 204, 201, 201]
```

2026-11-23 212 → 2026-12-22 201（-11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `aaaefc4e7358` · [字段定义](../../DATASET.md)*
