# GoogleCloudPlatform/k8s-aibom

⭐ 77 · Go · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/GoogleCloudPlatform/k8s-aibom) · [官网](https://googlecloudplatform.github.io/k8s-aibom/) · 组织维护

**为 Kubernetes AI 工作负载自动生成带证据的 ML-BOM 清单**

以 Kubernetes 控制器形式部署的非特权只读组件，从工作负载本身推导其 AI 身份：模型、推理运行时、agent 框架及外部 LLM API 调用，每个属性附带置信级别（declared/verified/inferred/unresolved）与证据定位符。输出为每工作负载的 CycloneDX 1.6 ML-BOM 及 AIBOM 资源状态摘要，支持 Sigstore 签名验证，输出面向 EU AI Act、NIST AI RMF、ISO/IEC 42001 等治理框架的清单证据。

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

- 识别推理服务、agent 框架、向量数据库、训练与评测五类工作负载
- 每属性带置信级别与证据定位符的四层置信模型
- 支持 Sigstore/TUF 签名验证的 verified 置信层级
- 无特权容器、无节点代理，仅经 Kubernetes API 只读观测

## 适用场景

- 为生产集群中的 AI 工作负载生成可审计清单
- 应对 EU AI Act/NIST AI RMF 的清单类合规要求
- 追踪工作负载实际调用的外部 LLM API 与部署的模型

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L22: k8s-aibom produces that evidence as a side effect of normal cluster operation. Install the controller, opt in a nam
> L47: The controller runs as a single Deployment in its own namespace. It requires no DaemonSet, no privileged container,
> L68: - **EU AI Act Article 12** — Logging requirements for high-risk AI systems. Article 12 requires the high-risk AI sy

## 星数曲线

```mermaid
xychart-beta
    title "GoogleCloudPlatform/k8s-aibom 星数(近 16 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-23", "2026-11-25", "2026-11-29"]
    y-axis "stars" 55 --> 79
    line [57, 60, 61, 62, 63, 57, 67, 68, 69, 70, 73, 74, 75, 76, 77, 77]
```

2026-10-26 57 → 2026-11-29 77（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `daebaccca4da` · [字段定义](../../DATASET.md)*
