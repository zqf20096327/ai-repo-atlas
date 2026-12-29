# openeverest/openeverest

⭐ 1,026 · Go · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/openeverest/openeverest) · [官网](https://openeverest.io/) · 组织维护

**Kubernetes 上的数据库、存储与 LLM 供给管理平台**

面向开发者的云原生数据库平台：在 Kubernetes 集群上供给和管理数据库、存储与 LLM 工作负载，提供 Web UI 与 everestctl CLI 两种入口，支持 MongoDB/PostgreSQL/MySQL 等数据库 operator，具备实例创建、扩缩容、备份自动化、监控与密码哈希存储等机制。可通过 Helm chart 或 CLI 安装，需既有 K8s 集群；v2 尚未 GA，API 可能变动，v1.x 为当前 GA 版本。提供商业支持与社区支持渠道。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 支持 Helm 与 everestctl CLI（含 headless 模式）两种安装方式
- 管理 MongoDB/PostgreSQL/MySQL 数据库 operator 与命名空间
- 提供 Web UI、初始管理员密码生成与哈希存储机制
- 可部署于云端或本地任意 Kubernetes 基础设施

## 适用场景

- 在 K8s 集群上以几次点击的方式创建数据库实例
- 为开发团队降低数据库管理开销并快速扩缩部署
- 统一管理云端与本地环境的数据工作负载

## 场景标签

 · 领域:云基础设施/数据库运维

## 证据(README 行号)

> L16: > This branch (`main`) carries OpenEverest v2, progressing toward GA — not yet for production. The architecture is 
> L20: OpenEverest is an open source cloud-native database platform that helps developers deploy code faster, scale deploy
> L162:    everestctl install --namespaces <namespace-name1>,<namespace-name2> --operator.mongodb=true --operator.postgres

## 星数曲线

```mermaid
xychart-beta
    title "openeverest/openeverest 星数(近 21 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 979 --> 1030
    line [983, 987, 990, 992, 996, 997, 996, 1000, 1002, 1001, 1005, 1006, 1012, 1013, 1015, 1017, 1018, 1022, 1025, 1026, 1026]
```

2026-11-30 983 → 2026-12-29 1,026（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `72b60c74e3af` · [字段定义](../../DATASET.md)*
