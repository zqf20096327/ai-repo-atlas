# GoogleCloudPlatform/k8s-aibom

⭐ 77 · Go · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/GoogleCloudPlatform/k8s-aibom) · [官网](https://googlecloudplatform.github.io/k8s-aibom/) · 组织维护

**从 Kubernetes 工作负载推导 AI 身份并生成 ML-BOM 的控制器**

k8s-aibom 是一个运行在 Kubernetes 集群中的非特权只读控制器：通过 Kubernetes API 观察推理服务、Agent 栈、向量数据库、训练与评测任务等工作负载，从镜像、容器参数、环境变量与卷挂载推导其所用的模型、运行时、Agent 框架与外部 LLM 提供商，每个属性附带置信分级（declared/verified/inferred/unresolved）与证据定位符，按工作负载输出 CycloneDX 1.6 ML-BOM 文档及 AIBOM 资源状态汇总。不修改 Pod，无需标签；输出可对接 EU AI Act、NIST AI RMF、ISO/IEC 42001 的清单类证据要求，但产品本身不认证合规。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以非特权只读控制器从工作负载本身推导 AI 身份，无需标签
- 每个 BOM 属性带置信分级与证据定位符，支持 Sigstore 签名验证升级为 verified
- 识别推理运行时、Agent 框架、向量库、训练/评测任务等多类工作负载
- 输出 byte-identical 的 CycloneDX 1.6 ML-BOM，适合 diff 追踪

## 适用场景

- 在受 AI 治理约束的集群中产出生产环境实际运行 AI 系统的可审计清单
- 合规审查者区分声明与启发式推断的模型/运行时信息
- 对接 EU AI Act 第 12/50 条、NIST AI RMF、ISO 42001 的证据材料
- 按命名空间开启后持续追踪 AI 工作负载镜像与摘要变化

## 场景标签

 · 领域:云原生/供应链安全与 AI 治理

## 证据(README 行号)

> L3: k8s-aibom makes the AI identity of every workload a Kubernetes-native fact, derived rather than declared: which mode
> L20: Organizations running AI workloads on Kubernetes — inference services, agent applications, RAG systems, training jo
> L49: The controller runs as a single Deployment in its own namespace. It requires no DaemonSet, no privileged container,

## 星数曲线

```mermaid
xychart-beta
    title "GoogleCloudPlatform/k8s-aibom 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-06", "2026-12-26"]
    y-axis "stars" 76 --> 79
    line [77, 78, 77, 77]
```

2026-11-27 77 → 2026-12-26 77（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `d4474b16e4dd` · [字段定义](../../DATASET.md)*
