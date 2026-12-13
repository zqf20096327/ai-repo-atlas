# stubbi/openclaw-operator

⭐ 400 · Go · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/stubbi/openclaw-operator) · [官网](https://paperclip.inc/openclaw) · 组织维护

**在 Kubernetes 上部署与管理 OpenClaw AI agent 实例的 operator**

面向在自有基础设施上自托管 OpenClaw agent 平台的用户：通过单个 OpenClawInstance 自定义资源将网络隔离、Secret 管理、持久存储、健康探针、Ingress 等编排为 9+ 个 Kubernetes 资源，并提供自愈、HPA 自动扩缩、S3 备份、自动更新回滚与磁盘就绪守卫等运维能力。agent 可经 K8s API 自主安装技能、修改配置（allowlist 策略校验）。要求 Kubernetes 1.28+ 与 Helm 3，经 OCI chart 或 Kustomize 安装。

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

- 单个 CRD 声明式定义整套 StatefulSet/Service/RBAC/NetworkPolicy/PVC/PDB/Ingress
- agent 经 K8s API 自主安装技能与修改配置，每次请求按 allowlist 策略校验
- S3 备份快照、自动更新含健康检查失败时自动回滚
- 默认硬化：非 root、只读根文件系统、default-deny NetworkPolicy、validating webhook

## 适用场景

- 在自有 Kubernetes 集群自托管 OpenClaw agent 而不用托管服务
- 多团队环境下按命名空间隔离部署 agent 实例
- 需要 agent 实例的备份、自动扩缩与故障自愈的运维场景

## 场景标签

 · 领域:云原生/AI agent 运维基础设施

## 证据(README 行号)

> L11: **Self-host OpenClaw AI agents on Kubernetes with production-grade security, observability, and lifecycle managemen
> L13: OpenClaw is an AI agent platform that acts on your behalf across Telegram, Discord, WhatsApp, and Signal. It manage
> L17: Deploying AI agents to Kubernetes involves more than a Deployment and a Service. You need network isolation, secret

## 星数曲线

```mermaid
xychart-beta
    title "stubbi/openclaw-operator 星数(近 7 点)"
    x-axis ["2026-11-14", "2026-11-19", "2026-11-20", "2026-11-26", "2026-11-28", "2026-12-10", "2026-12-13"]
    y-axis "stars" 398 --> 404
    line [403, 402, 401, 400, 399, 400, 400]
```

2026-11-14 403 → 2026-12-13 400（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `ed6fe49338b5` · [字段定义](../../DATASET.md)*
