# stubbi/hermes-operator

⭐ 47 · Go · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/stubbi/hermes-operator) · [官网](https://paperclip.inc/hermes-agent) · 个人维护

**在 Kubernetes 上以声明式方式部署管理 hermes-agent 的运维工具**

面向 Kubernetes 集群管理员的 operator：通过单个 HermesInstance CR 声明式驱动 StatefulSet、Service、PVC、NetworkPolicy、HPA、备份 CronJob 等全套资源，运行 nousresearch/hermes-agent（Python 多平台 AI agent）。关键机制包括 OCI 镜像自动更新与探测失败回滚、S3/restic 备份与一次性恢复、基于 SSA 的 GitOps 共存、per-CRD 校验 webhook、Tailscale Serve sidecar 暴露、Telegram/Discord/Slack/WhatsApp/Signal 网关声明。限制：容器需允许 root 启动的 SCC，与 OpenShift restricted 不兼容。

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

- 单个 HermesInstance CR 声明式管理 agent 全套 Kubernetes 资源
- OCI 镜像自动更新，含更新前备份与探测失败回滚
- S3 兼容备份（restic 快照）与声明式一次性恢复
- 基于 Server-Side Apply 的 agent 自配置审计与 GitOps 共存

## 适用场景

- 在 Kubernetes 集群中用 GitOps 流程部署和维护 hermes-agent 实例
- 为多平台聊天网关（Telegram/Slack 等）统一管理 agent 部署
- 需要备份恢复与自动更新回滚的 agent 生产运维
- 从 openclaw-operator 迁移到 hermes-agent

## 场景标签

 · 领域:云原生/AI agent 部署运维

## 证据(README 行号)

> L14: Kubernetes operator for nousresearch/hermes-agent: a Python-based self-improving multi-platform AI agent. Declarati
> L92: |**Cloud-native**|Helm chart, OLM bundle, plain kustomize manifests|All three are first-class. CRDs templated under

## 星数曲线

```mermaid
xychart-beta
    title "stubbi/hermes-operator 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-14", "2026-12-18", "2026-12-21", "2026-12-26", "2026-12-31", "2027-01-02"]
    y-axis "stars" 43 --> 48
    line [44, 45, 44, 45, 46, 47, 47]
```

2026-12-04 44 → 2027-01-02 47（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `917c2c85a258` · [字段定义](../../DATASET.md)*
