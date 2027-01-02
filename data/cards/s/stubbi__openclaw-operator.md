# stubbi/openclaw-operator

⭐ 403 · Go · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/stubbi/openclaw-operator) · [官网](https://paperclip.inc/openclaw) · 组织维护

**在 Kubernetes 上自托管 OpenClaw AI agent 实例的运维 operator**

面向 Kubernetes 集群管理员的 operator：通过单个 OpenClawInstance 自定义资源将 OpenClaw agent（跨 Telegram/Discord/WhatsApp/Signal 代理用户事务的 agent 平台）编排为 9+ 个 K8s 资源（StatefulSet、Service、RBAC、NetworkPolicy、PVC、PDB、Ingress 等）。提供非 root 加固与默认拒绝网络策略、Prometheus 指标、agent 通过 K8s API 的自配置（带 allowlist 校验）、S3 备份、HPA 自动伸缩、OCI registry 轮询自动更新与回滚。需 Kubernetes 1.28+ 与 Helm 3，另支持 Kustomize 安装。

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

- 单 CRD 声明式定义整套编排资源，SHA-256 配置哈希自动滚动更新
- agent 运行时自配置（安装技能/修改配置），每次请求经 allowlist 策略校验
- S3 快照备份、HPA 自动伸缩、健康检查失败自动回滚
- provider 无关配置，支持 Anthropic/OpenAI 等及 Ollama 本地 LLM sidecar

## 适用场景

- 在自己的 K8s 基础设施上自托管 OpenClaw agent 而不用托管服务
- 为团队多实例 agent 提供隔离、备份与自动伸缩的统一管理
- 气隙/国内区域通过 ClusterDefaults 减少重复镜像配置

## 场景标签

 · 领域:云原生/基础设施运维

## 证据(README 行号)

> L11: **Self-host OpenClaw AI agents on Kubernetes with production-grade security, observability, and lifecycle managemen
> L17: Deploying AI agents to Kubernetes involves more than a Deployment and a Service. You need network isolation, secret
> L59: |**Flexible**|Provider-agnostic config|Use any AI provider (Anthropic, OpenAI, or others) via environment variables

## 星数曲线

```mermaid
xychart-beta
    title "stubbi/openclaw-operator 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-20", "2027-01-01", "2027-01-02"]
    y-axis "stars" 398 --> 404
    line [399, 400, 402, 403, 403]
```

2026-12-04 399 → 2027-01-02 403（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `803f1a29afad` · [字段定义](../../DATASET.md)*
