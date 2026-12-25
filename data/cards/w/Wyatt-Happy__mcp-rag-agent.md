# Wyatt-Happy/mcp-rag-agent

⭐ 41 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/Wyatt-Happy/mcp-rag-agent) · 个人维护 · 中文 README

**面向个人与研发团队的自托管 RAG+MCP 智能知识工作台**

前后端一体的知识工作台：Vue 3.5 前端加 Django ASGI/Celery 后端，将文件上传解析、混合检索（Milvus 稠密向量与 BM25 融合重排）、流式问答与原文引用核验、3D 知识图谱放入同一界面。支持 MCP 协议注册本地只读工具、多步骤问答逐项汇报出处、Session/CSRF 与文件权限控制、X-Request-ID 请求跟踪。通过 Docker Compose 单机部署，模型 API 与模型权重由部署者提供，支持本机 GGUF 推理与 NVIDIA GPU 容器；另提供零后端浏览器演示模式与 Python 智能体运行时 SDK。Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合检索：Milvus 稠密向量 + BM25 候选 + bge-reranker 重排，RRF 融合并复核权限
- 多步骤问答，每项给出独立进度与可点击的原文引用
- MCP 协议接入部署者注册的本地只读工具，按授权范围调度
- 3D 知识球体展示实体、关系与出处；支持本机 GGUF 模型推理部署

## 适用场景

- 上传内部文档后进行带权限隔离的引用问答
- 自托管个人知识库并可视化知识图谱
- 让工作台跨多份文件做多步骤查找与核对

## 场景标签

`RAG` `文档问答` `知识图谱` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L20: **MCP RAG Agent** 把资料检索、流式问答和知识图谱放在同一个工作台。你可以先用浏览器预览，再把前后端部署到一台机器上。管理员、数据、模型和工具都由你自己配置。
> L135: |混合检索|检索服务融合 Milvus 稠密向量与 BM25 候选，再交给重排模型|
> L137: |智能体和工具|智能体运行时按授权范围调度工具。MCP 适配器由部署者注册可信的本地只读工具|

## 星数曲线

```mermaid
xychart-beta
    title "Wyatt-Happy/mcp-rag-agent 星数(近 3 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 31 --> 42
    line [32, 38, 41]
```

2026-12-23 32 → 2026-12-25 41（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `45bab6120f7d` · [字段定义](../../DATASET.md)*
