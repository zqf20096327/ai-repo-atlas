# stubbi/openclaw-operator

⭐ 402 · Go · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/stubbi/openclaw-operator) · [官网](https://paperclip.inc/openclaw) · 组织维护

**在 Kubernetes 上部署和管理 OpenClaw AI agent 实例的 operator**

Kubernetes operator，通过单个 OpenClawInstance 自定义资源将 OpenClaw agent 平台编排为 9+ 个 K8s 资源（StatefulSet、Service、RBAC、NetworkPolicy、PVC、Ingress 等）。提供默认安全加固（非 root、只读根文件系统、default-deny NetworkPolicy、webhook 校验）、Prometheus 指标、HPA 自动扩缩、S3 备份恢复、自动更新与失败回滚等生命周期管理。支持 agent 运行时通过 K8s API 自装技能/改配置，经 allowlist 策略校验。面向自托管 OpenClaw 的平台/运维团队，需 Kubernetes 1.28+ 与 Helm 3。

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

- 单 CRD 声明式定义完整 K8s 资源栈并自愈
- agent 自配置机制：运行时安装技能/改配置，operator 按 allowlist 校验
- S3 备份、OCI registry 自动更新与失败自动回滚、HPA 扩缩容
- 可挂载 Ollama/Chromium/Tailscale 等 sidecar

## 适用场景

- 在自有集群上自托管 OpenClaw agent 平台
- 多团队共享集群中按命名空间隔离部署 agent 实例
- 需要备份、定时快照与自动回滚的 agent 生产运维

## 场景标签

 · 领域:云原生/LLM 基础设施

## 证据(README 行号)

> L13: OpenClaw is an AI agent platform that acts on your behalf across Telegram, Discord, WhatsApp, and Signal. It manage
> L17: Deploying AI agents to Kubernetes involves more than a Deployment and a Service. You need network isolation, secret
> L59: |**Flexible**|Provider-agnostic config|Use any AI provider (Anthropic, OpenAI, or others) via environment variables

## 星数曲线

```mermaid
xychart-beta
    title "stubbi/openclaw-operator 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-10", "2026-12-20", "2026-12-29"]
    y-axis "stars" 398 --> 403
    line [399, 400, 402, 402]
```

2026-11-30 399 → 2026-12-29 402（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `8360c9a3e8d8` · [字段定义](../../DATASET.md)*
