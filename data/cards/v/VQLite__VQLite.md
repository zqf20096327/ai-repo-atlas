# VQLite/VQLite

⭐ 92 · Go · 推送 2026-12-17 · [GitHub](https://github.com/VQLite/VQLite) · 组织维护 · 中文 README

**轻量向量相似搜索引擎：为文档级向量检索提供 RESTful/gRPC 服务**

基于 Google ScaNN 构建的向量相似搜索引擎，以文档为管理维度、支持一个文档对应多个向量，并可内置存储元数据而不依赖 MySQL/Redis 等额外存储。提供 RESTful API、gRPC API 与 Python SDK（含自动重试、重连与输入校验）。README 说明动机是现有向量引擎通常需要 Kubernetes 多副本集群、资源开销大，VQLite 面向需要简单部署的场景。运行要求 Linux 或 macOS 与 Golang，提供源码编译与 Docker 两种部署方式，推荐 Docker。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以文档为维度管理数据，单文档支持多向量
- 内置元数据存储，无需依赖 MySQL/Redis 等外部存储
- 提供 RESTful API、gRPC API 与 Python SDK（HTTP 与 gRPC）
- 核心检索基于 Google ScaNN

## 适用场景

- 为应用搭建轻量级向量相似检索服务
- 文档包含多个向量且需统一管理元数据的场景
- 无 Kubernetes 集群环境下部署向量检索

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L5: VQLite is a lightweight and simple vector similarity search engine based on Google ScaNN. VQLite provides a simple R
> L9: Commonly used vector similarity search engines (such as Milvus, Qdrant, Vearch) are managed by vector dimensions and
> L45: We provide two ways to use it, compiling from source code and using Docker. We recommend using the Docker.

## 星数曲线

```mermaid
xychart-beta
    title "VQLite/VQLite 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-19"]
    y-axis "stars" 91 --> 93
    line [92, 92]
```

2026-12-18 92 → 2026-12-19 92（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `4a1913caaef8` · [字段定义](../../DATASET.md)*
