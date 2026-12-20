# GoogleCloudPlatform/k8s-aibom

⭐ 77 · Go · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/GoogleCloudPlatform/k8s-aibom) · [官网](https://googlecloudplatform.github.io/k8s-aibom/) · 组织维护

**给 Kubernetes 集群内 AI 工作负载生成 ML-BOM 清单的控制器**

以 Kubernetes 控制器形式运行的只读组件：通过标准 K8s API 观察工作负载，识别其运行的模型、推理运行时、agent 框架、调用的外部 LLM API 与向量数据库，为每个工作负载生成带置信等级（declared/verified/inferred/unresolved）与证据定位的 CycloneDX 1.6 ML-BOM。面向在 Kubernetes 上运行 AI 工作负载、需要可审计清单的组织，输出可用于 EU AI Act、NIST AI RMF、ISO/IEC 42001 等框架的清单证据。非特权运行，无需 DaemonSet 或节点级 agent，不读取密钥值。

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

- 为每个 AI 工作负载生成带证据与置信等级的 CycloneDX 1.6 ML-BOM
- 识别推理运行时（vLLM/TGI/Triton/Ollama 等）、agent 框架、向量库与训练任务
- 支持 Sigstore 签名验证的 verified 置信层与 TUF 信任根配置
- 非特权、只读控制器，输出字节级可复现的 BOM

## 适用场景

- 为生产集群中的 AI 工作负载生成可审计清单
- 满足 EU AI Act 第 12/50 条、NIST AI RMF 的清单留证要求
- 对集群内推理服务、agent 应用与训练任务做供应链追踪

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: k8s-aibom makes the AI identity of every workload a Kubernetes-native fact, derived rather than declared: which mode
> L30: **Inference services.** Deployments, StatefulSets, DaemonSets, KServe `InferenceService`, NVIDIA Dynamo `DynamoGrap
> L49: The controller runs as a single Deployment in its own namespace. It requires no DaemonSet, no privileged container,

## 星数曲线

```mermaid
xychart-beta
    title "GoogleCloudPlatform/k8s-aibom 星数(近 6 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-25", "2026-12-03", "2026-12-06", "2026-12-20"]
    y-axis "stars" 74 --> 79
    line [75, 76, 77, 78, 77, 77]
```

2026-11-21 75 → 2026-12-20 77（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `87b5567f9f71` · [字段定义](../../DATASET.md)*
