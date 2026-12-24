# stubbi/openclaw-operator

⭐ 402 · Go · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/stubbi/openclaw-operator) · [官网](https://paperclip.inc/openclaw) · 组织维护

**在 Kubernetes 上部署管理 OpenClaw AI agent 实例的 operator**

Go 编写的 Kubernetes operator，通过 OpenClawInstance 自定义资源将 OpenClaw agent 部署调和为 StatefulSet、Service、RBAC、NetworkPolicy、PVC 等资源栈，覆盖安全加固（非 root、只读文件系统、default-deny 网络策略）、Prometheus 指标、HPA 自动扩缩、S3 备份恢复与自动回滚。支持 agent 通过 K8s API 自装技能并经允许列表校验。需 Kubernetes 1.28+ 与 Helm 3，以 Helm chart 或 Kustomize 安装，面向自托管 OpenClaw 的基础设施运维者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单个 CRD 声明完整部署栈：StatefulSet、Service、RBAC、NetworkPolicy、PVC、PDB、Ingress 等
- agent 自配置机制：运行时安装技能、修改配置，每次请求经允许列表校验
- S3 备份快照、自动更新失败回滚与 5 分钟漂移检测
- 可选 Ollama/Chromium/Tailscale sidecar

## 适用场景

- 在自己的 Kubernetes 集群自托管 OpenClaw agent 而非使用托管服务
- 为团队按命名空间隔离部署多个 agent 实例
- 需要对 agent 工作区做定时备份与灾后恢复的运维场景

## 场景标签

 · 领域:云原生/基础设施

## 证据(README 行号)

> L11: **Self-host OpenClaw AI agents on Kubernetes with production-grade security, observability, and lifecycle managemen
> L17: Deploying AI agents to Kubernetes involves more than a Deployment and a Service. You need network isolation, secret
> L59: |**Flexible**|Provider-agnostic config|Use any AI provider (Anthropic, OpenAI, or others) via environment variables

## 星数曲线

```mermaid
xychart-beta
    title "stubbi/openclaw-operator 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-12-10", "2026-12-20", "2026-12-24"]
    y-axis "stars" 398 --> 403
    line [401, 400, 399, 400, 402, 402]
```

2026-11-25 401 → 2026-12-24 402（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `40007ecc3cd8` · [字段定义](../../DATASET.md)*
