# VQLite/VQLite

⭐ 92 · Go · 推送 2026-12-21 · [GitHub](https://github.com/VQLite/VQLite) · 组织维护 · 中文 README

**给开发者的轻量向量相似度搜索引擎，文档级管理向量**

基于 Google ScaNN 的向量相似度搜索引擎，以文档为管理维度、支持一文档多向量及内嵌元数据存储，无需额外依赖 MySQL/Redis 等存储。提供 RESTful 与 gRPC API、HTTP/gRPC 双协议 Python SDK（含自动重连与输入校验），支持 mmap 读取排序向量以降低索引内存占用。要求 Linux/macOS 与 Golang，提供源码编译与 Docker 两种部署方式，配置经 vqlite.yaml 或 VQLITE_ 前缀环境变量。Benchmark 在 1300 万向量规模下给出 AWS 多机型 QPS 数据。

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

- 以文档为维度的向量管理，一文档多向量并内嵌元数据存储
- RESTful API、gRPC API 与 HTTP/gRPC Python SDK
- 核心检索基于 Google ScaNN
- enableMmap 可减少约 75% 索引内存占用

## 适用场景

- 为文本/图像 embedding 搭建自托管的相似度检索服务
- 以文档为单位管理多条向量及元数据的场景
- 资源有限、无需 Kubernetes 集群的单机向量检索部署

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L5: VQLite is a lightweight and simple vector similarity search engine based on Google ScaNN. VQLite provides a simple R
> L22: - [x] RESTful API
> L24: - [x] Python SDK (HTTP & gRPC)

## 星数曲线

```mermaid
xychart-beta
    title "VQLite/VQLite 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-23"]
    y-axis "stars" 91 --> 93
    line [92, 92]
```

2026-12-18 92 → 2026-12-23 92（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `2e63fa4743e2` · [字段定义](../../DATASET.md)*
