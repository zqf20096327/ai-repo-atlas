# stubbi/paperclip-operator

⭐ 34 · Go · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/stubbi/paperclip-operator) · [官网](https://paperclip.inc) · 个人维护

**在 Kubernetes 上部署管理 Paperclip AI agent 平台的 operator**

以 Kubernetes operator 形式管理开源 AI agent 编排平台 Paperclip：将数据库、密钥、存储、健康检查、网络隔离、扩缩容、备份与配置下发编码进单个 Instance 自定义资源并自动调和。支持 Helm/kubectl/Kustomize 安装，提供三种数据库模式（托管 PostgreSQL 17/外部库/PGlite）、Better Auth 认证（OAuth、邮箱验证、管理员引导）、S3 备份与对象存储、Prometheus 指标，以及隔离 Pod 形式的云沙箱运行时。需 Kubernetes 1.28+ 与 Helm 3 或 kubectl。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单个 Instance CRD 声明式定义整套资源栈（StatefulSet/Ingress/HPA/NetworkPolicy 等）
- 三种数据库模式：托管 PostgreSQL 17、外部库、内嵌 PGlite
- S3 备份快照与按时间点恢复到新实例
- Kubernetes Pod 隔离的云沙箱，含持久工作区与推理计量代理

## 适用场景

- 在 K8s 集群中生产级部署 Paperclip agent 平台
- 统一管理多个 Paperclip 实例的备份、扩缩容与自动更新
- 为 agent 运行时提供按命名空间隔离的沙箱环境

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9: **Deploy and manage Paperclip AI agent orchestration instances on Kubernetes with production-grade security, observa
> L11: Paperclip is an open-source AI agent orchestration platform. While you can deploy it manually, production Kubernete

## 星数曲线

```mermaid
xychart-beta
    title "stubbi/paperclip-operator 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-24", "2026-12-28", "2026-12-31"]
    y-axis "stars" 31 --> 35
    line [32, 33, 34, 34]
```

2026-12-02 32 → 2026-12-31 34（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `9a4f9394a19b` · [字段定义](../../DATASET.md)*
