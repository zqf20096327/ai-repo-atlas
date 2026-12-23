# GoogleCloudPlatform/k8s-aibom

⭐ 77 · Go · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/GoogleCloudPlatform/k8s-aibom) · [官网](https://googlecloudplatform.github.io/k8s-aibom/) · 组织维护

**为 Kubernetes AI 负载生成带证据的 CycloneDX ML-BOM 清单**

以非特权只读控制器形式部署在 Kubernetes 集群中，通过标准 API 观测推理服务、agent 栈、RAG 基础设施、训练与评测任务，从镜像、容器参数、环境变量、卷挂载中推导所用的模型、推理运行时、agent 框架与外部 LLM 提供方，为每个负载生成 CycloneDX 1.6 ML-BOM 及 AIBOM 状态摘要。每个属性带 confidence 标记（declared/verified/inferred/unresolved）与证据定位器，声明可通过 Sigstore 签名验证升级为 verified。输出面向 EU AI Act、NIST AI RMF、ISO/IEC 42001 的清单证据用途，产品本身不产生合规认证。面向在企业集群中运行 AI 负载并需产出可审计清单的组织。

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

- 对每类 AI 负载（推理/agent/RAG/训练/评测）应用类别专用检测器
- 四档置信度模型：declared/verified/inferred/unresolved，每属性附证据定位器
- Sigstore/TUF 签名验证可将声明升级为 verified（v1.5.0 起）
- 非特权控制器：无 DaemonSet、无特权容器、无需节点级 agent

## 适用场景

- 盘点生产集群中实际运行的模型、推理运行时与 agent 框架
- 为 EU AI Act/NIST AI RMF 合规流程提供部署清单证据
- 通过内容寻址的确定性 BOM 做 diff 式变更跟踪

## 场景标签

 · 领域:AI 治理/供应链安全/Kubernetes

## 证据(README 行号)

> L3: k8s-aibom makes the AI identity of every workload a Kubernetes-native fact, derived rather than declared: which mode
> L24: k8s-aibom produces that evidence as a side effect of normal cluster operation. Install the controller, opt in a nam
> L49: The controller runs as a single Deployment in its own namespace. It requires no DaemonSet, no privileged container,

## 星数曲线

```mermaid
xychart-beta
    title "GoogleCloudPlatform/k8s-aibom 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-03", "2026-12-06", "2026-12-23"]
    y-axis "stars" 75 --> 79
    line [76, 77, 78, 77, 77]
```

2026-11-24 76 → 2026-12-23 77（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `41d6e46f1eb5` · [字段定义](../../DATASET.md)*
