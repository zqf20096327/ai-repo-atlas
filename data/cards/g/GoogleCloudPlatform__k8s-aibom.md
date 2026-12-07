# GoogleCloudPlatform/k8s-aibom

⭐ 77 · Go · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/GoogleCloudPlatform/k8s-aibom) · [官网](https://googlecloudplatform.github.io/k8s-aibom/) · 组织维护

**K8s 控制器：自动盘点集群内 AI 工作负载并生成 ML-BOM**

以非特权、只读方式运行的 Kubernetes 控制器，通过标准 API 观察集群中的推理服务、agent 栈、RAG 基础设施、训练与评测任务，识别其使用的模型、推理运行时、agent 框架与外部 LLM 提供方，并按每个工作负载生成带证据定位符与置信分级（declared/verified/inferred/unresolved）的 CycloneDX 1.6 ML-BOM 文档。输出可映射到 EU AI Act、NIST AI RMF、ISO/IEC 42001 的清单证据，支持 Helm 与 kubectl 安装，Prometheus 指标计划于 v1.8 提供。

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

- 每工作负载生成 CycloneDX 1.6 ML-BOM，附置信分级与证据定位符
- 识别推理运行时、agent 框架、向量库、训练与评测框架及所调用的 LLM API
- Sigstore 签名验证可将声明升级为 verified 置信级
- 非特权单 Deployment 运行，无需 DaemonSet 或节点级 agent

## 适用场景

- 满足 EU AI Act / NIST AI RMF 要求的生产 AI 工作负载清单审计
- 掌握集群内实际运行的模型、运行时与外部 API 依赖
- 对声明内容做密码学验证以区分客户声明与启发式推断

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: k8s-aibom makes the AI identity of every workload a Kubernetes-native fact, derived rather than declared: which mode
> L49: The controller runs as a single Deployment in its own namespace. It requires no DaemonSet, no privileged container,
> L30: **Inference services.** Deployments, StatefulSets, DaemonSets, KServe `InferenceService`, NVIDIA Dynamo `DynamoGrap

## 星数曲线

```mermaid
xychart-beta
    title "GoogleCloudPlatform/k8s-aibom 星数(近 13 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-23", "2026-11-25", "2026-12-03", "2026-12-06", "2026-12-07"]
    y-axis "stars" 55 --> 80
    line [57, 67, 68, 69, 70, 73, 74, 75, 76, 77, 78, 77, 77]
```

2026-11-07 57 → 2026-12-07 77（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `bf22943e609d` · [字段定义](../../DATASET.md)*
