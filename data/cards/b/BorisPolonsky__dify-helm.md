# BorisPolonsky/dify-helm

⭐ 680 · Go Template · MIT · 推送 2026-12-17 · [GitHub](https://github.com/BorisPolonsky/dify-helm) · 个人维护

**在 Kubernetes 上以 Helm 部署 Dify 的图表**

提供 langgenius/dify 在 Kubernetes 集群上的 Helm Chart 部署方案，要求 Kubernetes 1.23+ 与 Helm 3.12+。Chart 编排 Dify 的完整组件拓扑：API、Web UI、Celery Worker/Beat、Sandbox、Agent 后端、Plugin Daemon、SSRF 代理与 Nginx 反向代理，并给出流量路由规则与网络架构图。支持接入外部 Redis（含 Sentinel）、PostgreSQL/MySQL、七种对象存储以及 Weaviate/Qdrant/Milvus 等多种向量数据库，可通过 helm repo 方式安装并可自定义生产配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- helm repo 一条命令安装 Dify 到 Kubernetes
- 编排 API/Web/Worker/Sandbox/Plugin Daemon 等完整组件
- 支持 Redis Sentinel、外部 PostgreSQL/MySQL
- 支持 S3/Azure/OSS/GCS 等 7 种对象存储与 8 种外部向量数据库

## 适用场景

- 在 Kubernetes 集群上部署 Dify LLM 应用
- 为生产环境接入自有的数据库、存储与向量库组件
- 通过 Helm 管理多组件 Dify 的升级与配置

## 场景标签

 · 领域:云原生/LLM 应用部署

## 证据(README 行号)

> L7: Deploy langgenius/dify, an LLM-based chatbot app on Kubernetes with Helm chart.
> L16: helm repo add dify https://borispolonsky.github.io/dify-helm
> L18: helm install my-release dify/dify

## 星数曲线

```mermaid
xychart-beta
    title "BorisPolonsky/dify-helm 星数(近 5 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-27", "2026-12-18"]
    y-axis "stars" 677 --> 681
    line [679, 678, 679, 680, 680]
```

2026-11-19 679 → 2026-12-18 680（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `fe3bb7e5b947` · [字段定义](../../DATASET.md)*
