# InftyAI/Nebula

⭐ 13 · Go · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/InftyAI/Nebula) · 组织维护

**跨云 GPU 资源调度控制面：把外部 GPU 容量接入 Kubernetes**

Go 编写的 GPUaaS 控制面，通过单个 Kubernetes API 在 NeoCloud、超大规模云和自有基础设施上运行 GPU 负载。机制：外部 GPU 容量以普通 Pod 形式暴露，采用 Karpenter 式 NodePool（策略：允许的 provider、成本/可用性选择、故障转移）与 NodeClaim（实例生命周期，finalizer 防止付费实例泄漏）拆分；Pod 通过 label 选择加入，webhook 注入调度门控，placement 控制器选 provider，虚拟 kubelet 启动真实实例。安装依赖 kubectl 部署到集群，Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 现有 Deployment/Job 通过 label 加入，无新工作负载类型
- 多 provider 支持：Modal、RunPod、AWS、自有 Kubernetes 集群
- NodeClaim + finalizer 保证付费实例回收，防止泄漏
- 内置仪表盘与按实例成本跟踪

## 适用场景

- 在多个 GPU 云供应商间按成本/可用性调度训练或推理负载
- 跨云故障转移，避免单一供应商容量不足时中断
- 用 Kubernetes API 统一管理自有集群与外部 GPU 实例

## 场景标签

 · 领域:AI 基础设施/GPU 云编排

## 证据(README 行号)

> L3: **The Control Plane for GPUaaS**
> L10: Run GPU workloads on any NeoCloud or hyperscaler or your own infrastructure through one Kubernetes API.
> L26: - **Multi-provider support.** Modal, RunPod, AWS, and your own Kubernetes clusters, with more providers coming soon

## 星数曲线

```mermaid
xychart-beta
    title "InftyAI/Nebula 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-03 13 → 2027-01-01 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `54d4b4d55d5c` · [字段定义](../../DATASET.md)*
