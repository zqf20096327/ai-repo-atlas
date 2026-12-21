# stubbi/openclaw-operator

⭐ 402 · Go · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/stubbi/openclaw-operator) · [官网](https://paperclip.inc/openclaw) · 组织维护

**在 Kubernetes 上部署和管理 OpenClaw AI agent 实例的 operator**

用 Go 编写的 Kubernetes operator，将 OpenClaw AI agent 平台部署到自托管集群：单个 OpenClawInstance CRD 声明式编排 StatefulSet、Service、RBAC、NetworkPolicy、PVC、Ingress 等 9+ 资源，提供非 root 加固、Prometheus 指标、HPA 自动扩缩、S3 备份、自动更新与回滚、实例挂起等生命周期管理。支持 agent 通过 K8s API 自主安装技能/修改配置（allowlist 校验）。通过 Helm 或 Kustomize 安装。OpenClaw 本体另有托管服务，此项目面向自托管用户。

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

- 单个 CRD 定义完整栈（StatefulSet/RBAC/NetworkPolicy/PVC/Ingress 等）
- agent 自配置：经 K8s API 自主安装技能、修改配置，allowlist 策略校验
- S3 备份/恢复、OCI registry 轮询自动更新与健康检查失败自动回滚
- provider 无关配置，可接任意 AI provider；sidecar 支持 Chromium/Ollama/Tailscale

## 适用场景

- 在自建 Kubernetes 集群上自托管 OpenClaw agent
- 为多团队提供带网络隔离与命名空间 RBAC 的 agent 部署
- 需要 agent 实例的监控、备份与自动更新运维能力

## 场景标签

 · 领域:AI agent 基础设施/云原生运维

## 证据(README 行号)

> L11: **Self-host OpenClaw AI agents on Kubernetes with production-grade security, observability, and lifecycle managemen
> L26: The operator reconciles this into a fully managed stack of 9+ Kubernetes resources: secured, monitored, and self-he
> L59: |**Flexible**|Provider-agnostic config|Use any AI provider (Anthropic, OpenAI, or others) via environment variables

## 星数曲线

```mermaid
xychart-beta
    title "stubbi/openclaw-operator 星数(近 6 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-11-28", "2026-12-10", "2026-12-20", "2026-12-21"]
    y-axis "stars" 398 --> 403
    line [401, 400, 399, 400, 402, 402]
```

2026-11-22 401 → 2026-12-21 402（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `bd356d643959` · [字段定义](../../DATASET.md)*
