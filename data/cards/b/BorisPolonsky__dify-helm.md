# BorisPolonsky/dify-helm

⭐ 680 · Go Template · MIT · 推送 2026-12-16 · [GitHub](https://github.com/BorisPolonsky/dify-helm) · 个人维护

**在 Kubernetes 上以 Helm 部署 Dify LLM 应用的图表**

为 langgenius/dify 提供的 Helm Chart，用于在 Kubernetes 集群中部署该 LLM 聊天应用。要求 Kubernetes 1.23+ 与 Helm 3.12+，通过 helm repo 安装。README 给出部署后的网络架构图与 Nginx 流量路由规则，列出 API、Web、Worker、Sandbox、Plugin Daemon 等 11 个核心组件及镜像与端口，并声明支持的 Redis、PostgreSQL/MySQL、7 种对象存储与 8 种外部向量数据库等外部组件。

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

- 一条 helm install 命令部署 Dify 到 Kubernetes
- 列出 11 个核心组件的镜像、端口与角色（API/Web/Worker/Sandbox/Plugin Daemon 等）
- 支持 Redis Sentinel、外部 PostgreSQL/MySQL、多种云对象存储
- 支持 Weaviate/Qdrant/Milvus 等多种外部向量数据库

## 适用场景

- 在生产 Kubernetes 集群中部署 Dify 平台
- 接入自建的 Redis、数据库或向量数据库运行 Dify
- 通过 Helm values 定制化配置 Dify 的生产环境

## 场景标签

 · 领域:LLM 基础设施/部署运维

## 证据(README 行号)

> L7: Deploy langgenius/dify, an LLM-based chatbot app on Kubernetes with Helm chart.
> L18: helm install my-release dify/dify

## 星数曲线

```mermaid
xychart-beta
    title "BorisPolonsky/dify-helm 星数(近 5 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-21", "2026-11-27", "2026-12-17"]
    y-axis "stars" 677 --> 681
    line [679, 678, 679, 680, 680]
```

2026-11-18 679 → 2026-12-17 680（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `53440e2a4087` · [字段定义](../../DATASET.md)*
