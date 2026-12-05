# qiantongtech/qKnow

⭐ 302 · Java · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/qiantongtech/qKnow) · [官网](https://community.qknow.ai/) · 组织维护 · 中文 README

**面向企业的知识增强 AI agent 平台：知识库+知识图谱+可视化编排**

qKnow 是一个以知识增强为核心的开源 AI agent 平台，将文档与业务数据整理为知识库和知识图谱，支持 RAG 检索问答、实体关系抽取与图谱可视化。通过可视化画布编排 Workflow、Chatflow 与 Agent，连接模型、知识、工具与 MCP 服务构建 Bot；应用实例机制可将一个 Bot 绑定不同知识资源复用到多个业务。技术栈为 JDK 17/Spring Boot 3/Vue 3，存储依赖 MySQL、Redis、Neo4j、Weaviate，提供 Docker Compose 与源码两种部署方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 知识库 RAG 与知识图谱（实体/关系/三元组抽取）结合的知识增强问答
- 可视化画布编排 Workflow、Chatflow、Agent，支持接入 MCP 服务
- 应用实例机制：同一 Bot 绑定不同知识资源复用到多个团队
- 检索测试可查看命中片段并调整全文/向量/混合检索、Top-K 与相似度阈值

## 适用场景

- 把产品手册、政策文档建成知识库做企业知识问答
- 从文档和数据库抽取实体关系构建行业知识图谱
- 搭建可查工单、调用业务 API 的客服支持 Bot
- 多个团队共享同一问答逻辑但使用各自的知识材料

## 场景标签

`RAG` `知识图谱` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L18: **qKnow is an open-source AI agent platform built around knowledge augmentation.** It combines knowledge bases, kno
> L42: Create a Workflow, Chatflow, or Agent in the AI Workspace, then drag and connect model, knowledge, tool, and logic 
> L93: |Model Integration|Configure and manage large language model services in one place. Integrate different model provi

## 星数曲线

```mermaid
xychart-beta
    title "qiantongtech/qKnow 星数(近 14 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-26", "2026-12-02", "2026-12-04", "2026-12-05"]
    y-axis "stars" 286 --> 303
    line [288, 287, 292, 295, 296, 297, 298, 299, 301, 300, 299, 300, 301, 302]
```

2026-11-02 288 → 2026-12-05 302（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `74c01216b73a` · [字段定义](../../DATASET.md)*
