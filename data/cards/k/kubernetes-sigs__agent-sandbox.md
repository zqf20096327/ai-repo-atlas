# kubernetes-sigs/agent-sandbox

⭐ 4,949 · Go · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/kubernetes-sigs/agent-sandbox) · [官网](https://agent-sandbox.sigs.k8s.io) · 组织维护

**给开发者提供管理 AI agent 隔离运行环境的 Kubernetes 沙箱编排器**

Kubernetes SIG Apps 旗下的控制器项目，提供 Sandbox CRD 与控制器，声明式管理有稳定身份、持久存储、单实例的长运行 Pod，弥补 Deployment/StatefulSet 对此类负载的不足。扩展模块提供 SandboxTemplate、SandboxClaim、SandboxWarmPool（预热池以降低分配延迟）。低层容器隔离委托给 gVisor/Kata Containers 等运行时，自身为沙箱编排层。提供 kubectl manifest、Go/Python SDK 与可选 Sandbox Router 反向代理。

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
- 扩展模块：模板、按需申领与预热池快速分配
- 低层隔离委托 gVisor/Kata Containers 等运行时（经 RuntimeClass）
- 提供 Go SDK、Python SDK（pip 包）与可选 HTTP 反向代理 Sandbox Router

## 适用场景

- 为执行不可信 LLM 生成代码提供隔离运行环境
- 强化学习训练与评测循环的高吞吐隔离沙箱（如 SWE-bench、Ray/RLlib）
- 开发者隔离、持久、可网络访问的云开发环境
- 托管需要稳定身份的单实例服务（build agent、小型数据库）

## 场景标签

 · 领域:云原生基础设施/AI agent 运行时

## 证据(README 行号)

> L10: **agent-sandbox enables easy management of isolated, stateful, singleton workloads, ideal for use cases like AI age
> L12: This project is developing a `Sandbox` Custom Resource Definition (CRD) and controller for Kubernetes, under the um
> L180: * **AI Agent Runtimes:** Isolated environments for executing untrusted, LLM-generated code.

## 星数曲线

```mermaid
xychart-beta
    title "kubernetes-sigs/agent-sandbox 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 4617 --> 4972
    line [4646, 4659, 4670, 4675, 4683, 4696, 4730, 4741, 4748, 4755, 4764, 4779, 4797, 4813, 4823, 4833, 4842, 4856, 4872, 4890, 4896, 4907, 4911, 4919, 4922, 4943]
```

2026-11-19 4,646 → 2026-12-18 4,943（+297）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `83660d2f9498` · [字段定义](../../DATASET.md)*
