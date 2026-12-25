# BorisPolonsky/dify-helm

⭐ 679 · Go Template · MIT · 推送 2026-12-24 · [GitHub](https://github.com/BorisPolonsky/dify-helm) · 个人维护

**在 Kubernetes 上以 Helm 部署 Dify LLM 应用**

提供把 langgenius/dify（基于 LLM 的聊天应用）部署到 Kubernetes 的 Helm chart。要求 Kubernetes 1.23+ 与 Helm 3.12+，通过 helm repo 添加后即可安装。README 描述部署的网络架构、Nginx 流量路由规则及核心组件清单（API、Web、Worker、Sandbox、Agent 后端、Plugin Daemon、SSRF 代理等），并列出支持的外部组件：Redis、PostgreSQL/MySQL、多种对象存储与多种向量数据库。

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

- 通过 helm repo add / helm install 一条命令部署 Dify 到 Kubernetes
- 部署架构包含 API、Web、Worker、Sandbox、Agent 后端、Plugin Daemon 等组件
- 支持 Redis、PostgreSQL/MySQL、Amazon S3 等对象存储及 Weaviate/Qdrant/Milvus 等向量数据库
- 提供完整网络架构图与 Nginx 路由规则说明

## 适用场景

- 在自己的 Kubernetes 集群上部署 Dify 聊天应用
- 为生产环境配置自定义安装与外部数据库/存储
- 了解 Dify 在 K8s 上的组件拓扑与流量路由

## 场景标签

 · 领域:LLM 基础设施/云原生部署

## 证据(README 行号)

> L7: Deploy langgenius/dify, an LLM-based chatbot app on Kubernetes with Helm chart.
> L16: helm repo add dify https://borispolonsky.github.io/dify-helm

## 星数曲线

```mermaid
xychart-beta
    title "BorisPolonsky/dify-helm 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-21", "2026-12-25"]
    y-axis "stars" 678 --> 681
    line [679, 680, 679, 679]
```

2026-11-26 679 → 2026-12-25 679（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `37d6da75b9ad` · [字段定义](../../DATASET.md)*
