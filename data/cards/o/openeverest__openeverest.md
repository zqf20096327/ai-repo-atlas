# openeverest/openeverest

⭐ 1,030 · Go · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/openeverest/openeverest) · [官网](https://openeverest.io/) · 组织维护

**面向开发者在 Kubernetes 上部署与管理数据库、存储与 LLM 的平台**

OpenEverest 是一个运行在 Kubernetes 上的开源云原生数据库平台，支持通过 Web UI 或 everestctl CLI 以数步操作启动数据库实例，提供 PostgreSQL、MySQL、MongoDB 等 operator 的安装开关、无缝扩缩、自动化备份、监控优化与商业支持通道。当前 main 分支为 v2（接近 GA，API 仍可能变动，未达生产可用），v1.x 为现行 GA 版本，v2 GA 后 v1 还将获得 6 个月的 bug 与安全修复。安装支持 Helm chart（默认推荐，含 cosign 签名的 OCI chart）与 CLI 向导/无头模式两种方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Helm chart 安装（含 oci://ghcr.io 上 cosign 签名的 pinned 版本）
- everestctl CLI 提供交互式向导与 --skip-wizard 无头安装
- 安装时按 namespace 启用 mongodb/postgresql/mysql operator
- Web UI 与 CLI 双入口，凭据以 hash 存储并通过 Secret 分发初始密码

## 适用场景

- 在云上或本地 Kubernetes 集群中一键拉起数据库实例
- DBA 团队统一管理多个 namespace 的数据库 operator 与备份
- 开发团队自建 DBaaS 以降低数据库运维开销

## 场景标签

 · 领域:云原生/数据库基础设施

## 证据(README 行号)

> L20: OpenEverest is an open source cloud-native database platform that helps developers deploy code faster, scale deploy
> L164:    everestctl install --namespaces <namespace-name1>,<namespace-name2> --operator.mongodb=true --operator.postgres

## 星数曲线

```mermaid
xychart-beta
    title "openeverest/openeverest 星数(近 21 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 983 --> 1034
    line [987, 990, 992, 996, 997, 996, 1000, 1002, 1001, 1005, 1006, 1012, 1013, 1015, 1017, 1018, 1022, 1025, 1026, 1027, 1030]
```

2026-12-02 987 → 2026-12-31 1,030（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `254b0ca7aa5e` · [字段定义](../../DATASET.md)*
