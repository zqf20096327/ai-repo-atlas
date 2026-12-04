# BorisPolonsky/dify-helm

⭐ 680 · Go Template · MIT · 推送 2026-11-30 · [GitHub](https://github.com/BorisPolonsky/dify-helm) · 个人维护

**在 Kubernetes 上以 Helm 部署 Dify LLM 应用**

为 Dify（基于 LLM 的聊天应用）提供 Helm Chart，面向需要在 Kubernetes 集群部署 Dify 的运维者。要求 Kubernetes 1.23+ 与 Helm 3.12+，通过 helm repo 一条命令安装；README 给出网络架构图、Nginx 路由规则与各组件镜像/端口表（API、Web、Worker、Sandbox、Agent Backend、Plugin Daemon 等），并列出支持的 Redis、外部数据库、对象存储与向量库。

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

- Helm Chart 一条命令部署 Dify 全组件
- 支持 Redis 单机/Sentinel 与 PostgreSQL/MySQL 外部数据库
- 支持 S3/OSS/COS 等七种对象存储
- 支持 Weaviate/Qdrant/Milvus 等八种外部向量库

## 适用场景

- 在 Kubernetes 集群部署自托管的 Dify 平台
- 生产环境外接数据库、对象存储与向量库
- 按 Helm values 定制化安装 Dify 组件

## 场景标签

 · 领域:LLM 基础设施/云原生部署

## 证据(README 行号)

> L7: Deploy langgenius/dify, an LLM-based chatbot app on Kubernetes with Helm chart.
> L10: - **Kubernetes**: 1.23+
> L11: - **Helm**: 3.12+

## 星数曲线

```mermaid
xychart-beta
    title "BorisPolonsky/dify-helm 星数(近 7 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-20", "2026-11-21", "2026-11-27", "2026-12-04"]
    y-axis "stars" 675 --> 681
    line [677, 676, 679, 678, 679, 680, 680]
```

2026-11-01 677 → 2026-12-04 680（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `da83b2ddfa93` · [字段定义](../../DATASET.md)*
