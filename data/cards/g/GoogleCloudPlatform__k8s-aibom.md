# GoogleCloudPlatform/k8s-aibom

⭐ 77 · Go · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/GoogleCloudPlatform/k8s-aibom) · [官网](https://googlecloudplatform.github.io/k8s-aibom/) · 组织维护

**为 Kubernetes AI 工作负载生成 CycloneDX ML-BOM 清单的控制器**

运行在 Kubernetes 集群内的非特权只读控制器，从工作负载规范与 Pod 状态推导 AI 身份（模型、推理运行时、Agent 框架、向量库、训练/评测框架及调用的外部 LLM API），为每个工作负载生成带证据定位与置信分级的 CycloneDX 1.6 ML-BOM，写入 AIBOM 资源状态与外部 sink。置信分四级（declared/verified/inferred/unresolved），支持 Sigstore 签名验证升级为 verified。面向在 K8s 上运行 AI 工作负载并进行治理审计的组织，输出可用于 EU AI Act、NIST AI RMF、ISO/IEC 42001 的清单证据，但不生成合规日志也不认证合规。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按类别识别推理服务、Agent 框架、向量库、训练与评测工作负载
- 每个属性带置信分级与证据定位，签名验证可升级为 verified
- 以 CycloneDX 1.6 ML-BOM 输出，相同输入产出字节一致的 BOM
- 非特权单 Deployment 运行，经标准 Kubernetes API 观察，无需标签

## 适用场景

- 为生产集群中的 AI 工作负载生成可审计的运行时清单
- 对接 EU AI Act / NIST AI RMF / ISO 42001 的盘点证据需求
- 通过 kubectl 插件解码并核验工作负载的 AIBOM 内容

## 场景标签

 · 领域:云原生/AI 治理与供应链安全

## 证据(README 行号)

> L3: k8s-aibom makes the AI identity of every workload a Kubernetes-native fact, derived rather than declared: which mode
> L20: Organizations running AI workloads on Kubernetes — inference services, agent applications, RAG systems, training jo
> L49: The controller runs as a single Deployment in its own namespace. It requires no DaemonSet, no privileged container,

## 星数曲线

```mermaid
xychart-beta
    title "GoogleCloudPlatform/k8s-aibom 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-12-03", "2026-12-06", "2026-12-22"]
    y-axis "stars" 75 --> 79
    line [76, 77, 78, 77, 77]
```

2026-11-23 76 → 2026-12-22 77（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `667088990121` · [字段定义](../../DATASET.md)*
