# DecisionsDev/odm-ondocker

⭐ 54 · Shell · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/DecisionsDev/odm-ondocker) · [官网](https://odmdev.github.io/odm-ondocker/) · 组织维护

**用 Docker Compose 部署 IBM ODM 决策管理平台的部署资料库**

集中提供在 Docker 中部署 IBM Operational Decision Manager 的材料：包含构建 ODM 各运行时镜像的 Dockerfile，以及 docker-compose 描述文件，可完成构建、推送到镜像仓库并从开发、预生产到生产运行整套拓扑。提供单机镜像（开发）、标准拓扑（预生产）、集群拓扑（生产，可伸缩容器数）三种部署路径，适用于 ODM Standard V9.0.x 及早至 v8.11.x 版本。依赖用户持有 IBM ODM 及其生产许可，仓库本身以 Apache 2.0 发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 Dockerfile 与 docker-compose 描述文件部署 ODM 拓扑
- 覆盖开发（单镜像）、预生产（标准拓扑）、生产（集群可伸缩）三种环境
- 支持 ODM Standard V9.0.x 及早至 v8.11.x 版本
- 另有配套仓库支持 Kubernetes 部署，官方镜像发布于 Docker Hub

## 适用场景

- 在开发环境用单容器镜像快速搭建 ODM
- 以 docker-compose 编排 ODM 各组件的预生产拓扑
- 以集群拓扑部署可伸缩的生产环境决策服务

## 场景标签

 · 领域:企业软件/业务规则部署

## 证据(README 行号)

> L10: This repository centralizes the material to deploy IBM Operational Decision Manager in Docker.
> L13: IBM ODM is a decisioning platform to automate your business policies. Business rules are used at the heart of the p
> L35: Apache 2.0

## 星数曲线

```mermaid
xychart-beta
    title "DecisionsDev/odm-ondocker 星数(近 2 点)"
    x-axis ["2026-11-13", "2026-12-12"]
    y-axis "stars" 53 --> 55
    line [54, 54]
```

2026-11-13 54 → 2026-12-12 54（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `e45c15462cf1` · [字段定义](../../DATASET.md)*
