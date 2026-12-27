# mariadb-operator/mariadb-operator

⭐ 1,045 · Go · MIT · 推送 2026-12-27 · [GitHub](https://github.com/mariadb-operator/mariadb-operator) · [官网](https://github.com/mariadb-operator/mariadb-operator/blob/main/docs/README.md) · 组织维护

**用 Kubernetes CRD 声明式部署与运维 MariaDB 的云原生 Operator**

面向 Kubernetes 环境的 MariaDB Operator：通过 CRD 声明式管理 MariaDB 实例，支持异步复制、Galera 同步多主、跨集群复制与 MaxScale 代理等高可用拓扑。运维能力覆盖物理/逻辑备份、多存储后端（S3、Azure Blob、PVC 等）、时间点恢复、滚动更新与蓝绿零停机升级、TLS 证书与 root 密码轮换、Prometheus 指标及 cert-manager/prometheus-operator 原生集成。通过 Helm、OLM 或静态清单安装，仅兼容官方 MariaDB 镜像。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持异步复制、Galera 多主与跨集群多区域拓扑
- 备份与恢复：mariadb-backup/mariadb-dump、S3/Azure/PVC 存储、PITR 时间点恢复
- 集成 cert-manager 与 prometheus-operator，自动创建 Certificate/ServiceMonitor 资源
- 蓝绿零停机更新与 ReplicasFirstPrimaryLast 滚动更新策略

## 适用场景

- 在 Kubernetes 上声明式部署与扩缩 MariaDB 集群
- 为数据库配置定时备份、加密与灾难恢复策略
- 零停机完成数据库版本升级与蓝绿切换
- 将已有 MariaDB 实例迁移到 Kubernetes 并统一 GitOps 管理

## 场景标签

 · 领域:云原生基础设施/数据库运维

## 证据(README 行号)

> L19: Run and operate MariaDB in a cloud native way. Declaratively manage your MariaDB using Kubernetes CRDs rather than 
> L53: - Install it using helm, OLM or static manifests.

## 星数曲线

```mermaid
xychart-beta
    title "mariadb-operator/mariadb-operator 星数(近 10 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-02", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-27"]
    y-axis "stars" 1041 --> 1048
    line [1042, 1043, 1044, 1046, 1047, 1046, 1045, 1044, 1045, 1045]
```

2026-11-28 1,042 → 2026-12-27 1,045（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `007acb8a9886` · [字段定义](../../DATASET.md)*
