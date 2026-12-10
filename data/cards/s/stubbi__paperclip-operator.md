# stubbi/paperclip-operator

⭐ 32 · Go · Apache-2.0 · 推送 2026-11-23 · [GitHub](https://github.com/stubbi/paperclip-operator) · [官网](https://paperclip.inc) · 个人维护

**在 Kubernetes 上部署与管理 Paperclip AI Agent 平台实例的 Operator**

用 Go 编写的 Kubernetes Operator：将 Paperclip（开源 AI Agent 编排平台）的部署需求编码为单个 Instance 自定义资源，自动生成 StatefulSet、Service、PVC、NetworkPolicy、Ingress、HPA、PDB 等资源并持续调和。支持三种数据库模式（托管 PostgreSQL 17、外部数据库、PGlite 嵌入）、Better Auth 认证生命周期、加密密钥管理、S3 对象存储、定时备份、Prometheus 指标与云沙箱 Pod 隔离执行。面向需要在 Kubernetes 上运行 Paperclip 的运维与平台团队。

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

- 单个 Instance CRD 声明整套资源栈，自动调和与自愈
- 托管 PostgreSQL 17 供给与定时 S3 快照备份、时间点恢复
- LLM API key 从 Kubernetes Secret 透传，模型由 Paperclip 从 provider API 自动发现
- 云沙箱：隔离 Pod、持久工作区、推理计量代理与多命名空间隔离

## 适用场景

- 在 Kubernetes 集群中以声明式方式部署 Paperclip 实例
- 多副本部署需共享文件时配置 S3/MinIO/R2 对象存储
- 按企业命名空间隔离 Agent 沙箱 Pod 并做资源分级
- 为 Paperclip 实例配置定时备份与自动扩缩容

## 场景标签

 · 领域:云原生/Kubernetes 基础设施

## 证据(README 行号)

> L9: **Deploy and manage Paperclip AI agent orchestration instances on Kubernetes with production-grade security, observa
> L11: Paperclip is an open-source AI agent orchestration platform. While you can deploy it manually, production Kubernete

## 星数曲线

```mermaid
xychart-beta
    title "stubbi/paperclip-operator 星数(近 4 点)"
    x-axis ["2026-11-11", "2026-11-18", "2026-11-22", "2026-12-10"]
    y-axis "stars" 29 --> 33
    line [30, 31, 32, 32]
```

2026-11-11 30 → 2026-12-10 32（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `f3c27847c5b9` · [字段定义](../../DATASET.md)*
