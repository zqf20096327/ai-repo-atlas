# stubbi/openclaw-operator

⭐ 402 · Go · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/stubbi/openclaw-operator) · [官网](https://paperclip.inc/openclaw) · 组织维护

**在 Kubernetes 上声明式部署与管理 OpenClaw AI agent 实例的 operator**

以 Go 编写的 Kubernetes operator，将 OpenClaw agent 实例编码为单个 OpenClawInstance CRD，调和为 StatefulSet、Service、RBAC、NetworkPolicy、PVC 等 9+ 资源。提供非 root 默认加固、Prometheus 指标、S3 备份恢复、HPA 自动扩缩、内容哈希触发的配置滚动更新，以及经允许列表校验的 agent 自配置机制（安装技能、修改配置）。通过 Helm 或 Kustomize 安装，供在自己的基础设施上自托管 OpenClaw 的运维者使用。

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

- 单个 OpenClawInstance CRD 声明完整资源栈并支持内容哈希自动滚动更新
- agent 通过 OpenClawSelfConfig 自主安装技能/改配置，所有请求经允许列表策略校验
- S3 备份恢复、HPA 自动扩缩、ENOSPC 磁盘就绪探针与 5 分钟漂移检测
- provider 无关配置：经环境变量接入任意 AI provider，可选 Ollama/Chromium sidecar

## 适用场景

- 在自己的 Kubernetes 集群上自托管 OpenClaw agent，替代托管托管服务
- 以 GitOps/CRD 方式批量管理多个 agent 实例的配置与生命周期
- 需要网络隔离、密钥管理与自动备份的生产级 agent 部署
- 气隙环境或中国区域通过 ClusterDefaults 统一镜像与配置

## 场景标签

 · 领域:云原生/基础设施

## 证据(README 行号)

> L11: **Self-host OpenClaw AI agents on Kubernetes with production-grade security, observability, and lifecycle managemen
> L17: Deploying AI agents to Kubernetes involves more than a Deployment and a Service. You need network isolation, secret
> L59: |**Flexible**|Provider-agnostic config|Use any AI provider (Anthropic, OpenAI, or others) via environment variables

## 星数曲线

```mermaid
xychart-beta
    title "stubbi/openclaw-operator 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-10", "2026-12-20", "2026-12-26"]
    y-axis "stars" 398 --> 403
    line [400, 399, 400, 402, 402]
```

2026-11-27 400 → 2026-12-26 402（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `24da33ce1f9d` · [字段定义](../../DATASET.md)*
