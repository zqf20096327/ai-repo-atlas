# qiantongtech/qKnow

⭐ 302 · Java · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/qiantongtech/qKnow) · [官网](https://community.qknow.ai/) · 组织维护 · 中文 README

**面向企业知识场景的开源 AI Agent 构建平台**

qKnow 围绕知识增强构建：将手册、政策与业务数据整理为知识库和知识图谱，在可视化画布上连接模型、知识与工具节点编排 Workflow、Chatflow 与 Agent（Bot），再通过应用中心绑定 Bot 与知识资源生成可复用的应用实例。支持从文档或数据库抽取实体与关系构建图谱，提供全文/向量/混合检索测试与引用溯源。技术栈为 JDK 17 + Spring Boot 3 + Spring AI 后端、Vue 3 前端，依赖 MySQL、Redis、Neo4j、Weaviate 存储，提供 Docker Compose 与源码两种部署方式。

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

- 知识库 RAG 与知识图谱问答结合，支持实体/关系抽取与图谱可视化
- 可视化画布编排 Workflow、Chatflow、Agent，可接入 MCP 服务与业务 API
- 检索测试支持全文/向量/混合搜索，可调 Top-K 与相似度阈值，答案附引用溯源
- 应用复用机制：一个 Bot 可绑定不同知识资源生成多个应用实例

## 适用场景

- 把产品手册、政策文件整理成知识库供团队问答
- 构建能查工单进度、答产品问题的客服 Bot
- 从文档和数据库抽取实体关系构建企业知识图谱
- 多个团队复用同一问答逻辑但绑定各自的知识材料

## 场景标签

`RAG` `知识图谱` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L18: **qKnow is an open-source AI agent platform built around knowledge augmentation.** It combines knowledge bases, kno
> L42: Create a Workflow, Chatflow, or Agent in the AI Workspace, then drag and connect model, knowledge, tool, and logic 
> L118: |Backend|JDK 17, Spring Boot 3, Spring Security, MyBatis-Plus, Spring AI|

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
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `d6b43db7d815` · [字段定义](../../DATASET.md)*
