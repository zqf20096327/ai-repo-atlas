# kubernetes-sigs/agent-sandbox

⭐ 4,990 · Go · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/kubernetes-sigs/agent-sandbox) · [官网](https://agent-sandbox.sigs.k8s.io) · 组织维护

**Kubernetes 上管理隔离有状态单例工作负载的沙箱编排器**

kubernetes-sigs 下的 Kubernetes 控制器项目，SIG Apps 旗下：提供 Sandbox CRD 与控制器，为需要长运行、有状态、单实例、稳定身份与持久存储的工作负载提供声明式 API。定位为沙箱编排器，底层隔离委托给 gVisor/Kata Containers 等运行时（经 RuntimeClass）。扩展模块提供 SandboxTemplate、SandboxClaim、SandboxWarmPool（预热池降低启动延迟）。定位场景包括 AI agent 运行时（执行 LLM 生成代码的隔离环境）与 RL 训练评测循环。经 kubectl apply/Helm/OLM 安装，附 Go 与 Python SDK 及可选 Sandbox Router 反向代理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Sandbox CRD：稳定身份、持久存储、生命周期管理（创建/定时删除/暂停/恢复）
- SandboxWarmPool 预热池快速分配沙箱，支持低延迟 claim
- 隔离委托 gVisor/Kata Containers（经 RuntimeClass），面向不可信代码运行
- 提供 Go SDK、Python SDK 与可选 Sandbox Router 反向代理

## 适用场景

- 为 AI agent 提供执行 LLM 生成代码的隔离运行环境
- 为 RL 训练与评测循环（如 SWE-bench）提供高吞吐隔离沙箱
- 托管需要稳定身份的单实例有状态服务
- 为开发者提供隔离、持久、可网络访问的云开发环境

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L10: **agent-sandbox enables easy management of isolated, stateful, singleton workloads, ideal for use cases like AI age
> L12: This project is developing a `Sandbox` Custom Resource Definition (CRD) and controller for Kubernetes, under the um
> L187: * **AI Agent Runtimes:** Isolated environments for executing untrusted, LLM-generated code.

## 星数曲线

```mermaid
xychart-beta
    title "kubernetes-sigs/agent-sandbox 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 4667 --> 5019
    line [4696, 4730, 4741, 4748, 4755, 4764, 4779, 4797, 4813, 4823, 4833, 4842, 4856, 4872, 4890, 4896, 4907, 4911, 4919, 4922, 4943, 4949, 4954, 4959, 4968, 4980, 4990]
```

2026-11-25 4,696 → 2026-12-24 4,990（+294）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `ffea59e0b547` · [字段定义](../../DATASET.md)*
