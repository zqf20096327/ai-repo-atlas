# stubbi/hermes-operator

⭐ 44 · Go · Apache-2.0 · 推送 2026-11-30 · [GitHub](https://github.com/stubbi/hermes-operator) · [官网](https://paperclip.inc/hermes-agent) · 个人维护

**在 Kubernetes 上声明式部署运维 hermes-agent 的 operator**

面向 NousResearch hermes-agent（Python 多平台自改进 AI agent）的 Kubernetes operator：单个 HermesInstance CR 驱动 StatefulSet、Service、PVC、NetworkPolicy、HPA、备份 CronJob 等全套资源的编排与调和。提供默认拒绝网络策略、容器安全上下文、webhook 校验、S3/restic 备份与一键恢复、OCI 仓库自动更新及失败回滚、基于 SSA 的 GitOps 共存、Prometheus/Grafana 可观测性，以及 Telegram/Discord/Slack/WhatsApp/Signal 网关与 OpenClaw 一键迁移。要求 Kubernetes 1.28–1.32，容器需允许 root 启动的 SCC。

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

- 单 CR 声明式管理 agent 全套 K8s 资源，支持 FluxCD/Argo GitOps 共存
- S3 兼容 restic 备份（定时/删除前/更新前）与声明式一键恢复
- OCI 仓库通道化自动更新，探测失败自动回滚
- 五大消息平台网关与 Tailscale Serve 私网暴露

## 适用场景

- 在 K8s 集群中以声明式方式长期运行 hermes-agent 实例
- 通过 GitOps 流水线管理 agent 部署与自动更新
- 为 agent 配置多平台消息网关并定期备份工作区

## 场景标签

 · 领域:AI 基础设施/云原生运维

## 证据(README 行号)

> L14: Kubernetes operator for nousresearch/hermes-agent: a Python-based self-improving multi-platform AI agent. Declarati
> L30: # 1. Install the CRDs and operator via Helm (OCI chart; Helm 3.8+).

## 星数曲线

```mermaid
xychart-beta
    title "stubbi/hermes-operator 星数(近 9 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-20", "2026-11-26", "2026-11-28", "2026-12-02"]
    y-axis "stars" 38 --> 46
    line [39, 40, 39, 42, 43, 44, 45, 44, 44]
```

2026-10-30 39 → 2026-12-02 44（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `5333ebd26c45` · [字段定义](../../DATASET.md)*
