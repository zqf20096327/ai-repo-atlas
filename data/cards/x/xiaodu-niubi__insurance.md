# xiaodu-niubi/insurance

⭐ 3 · Jupyter Notebook · 推送 2026-12-04 · [GitHub](https://github.com/xiaodu-niubi/insurance) · 个人维护 · 中文 README

**前后端分离的保险商城与 AI 保险顾问系统**

将保险产品浏览、家庭成员管理、模拟投保与 AI 咨询集成在同一应用：前端 React/Ant Design 提供商城与顾问界面，后端 FastAPI 承接业务，Agent 层用 LangChain/LangGraph 编排多轮对话、工具调用与保障方案生成；条款知识库支持 PDF 解析、父子分块、向量与 BM25 混合检索及重排。投保、支付、保单与理赔均为模拟演示，需对接保险公司才可正式承保。本地运行依赖 Python/uv、Node.js 与 Docker Compose。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 智能顾问支持多轮对话、流式回复、候选产品展示与保障建议
- 条款知识库：PDF 解析、父子分块、稠密向量与 BM25 混合检索、结果重排
- 保险商城覆盖产品筛选、收藏对比、模拟投保、保单与理赔登记
- 基础服务（PostgreSQL、Milvus、etcd、MinIO、Attu）由 Docker Compose 一键启动

## 适用场景

- 搭建带 AI 咨询功能的保险产品演示或教学项目
- 体验基于 RAG 的保险条款问答与需求化产品推荐
- 参考 LangGraph Agent 与混合检索的完整工程实现

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L3: 安心保是一个前后端分离的保险项目，将保险产品浏览、家庭成员管理、模拟投保和 AI 保险咨询放在同一个应用中。
> L43: |Agent|LangChain、LangGraph、DeepSeek|对话编排、工具调用、会话状态与方案生成|
> L32: |条款知识库|PDF 条款解析、父子分块、向量与关键词混合检索、检索结果重排|

## 星数曲线

```mermaid
xychart-beta
    title "xiaodu-niubi/insurance 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-20"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-17 3 → 2026-12-20 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `cb9fb3e806f3` · [字段定义](../../DATASET.md)*
