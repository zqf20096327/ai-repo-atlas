# Tabish0007/Infer-broker

⭐ 7 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/Tabish0007/Infer-broker) · 个人维护

**K8s 上多团队自助 GPU 推理平台，带配额队列与按团队计费**

面向企业的 Kubernetes GPU 推理平台：为每个团队一键创建 namespace、ResourceQuota、LimitRange、NetworkPolicy 与 Kueue LocalQueue；通过 Kueue ClusterQueue/cohorts/WorkloadPriorityClass 管理共享 GPU 池的准入，避免队列饥饿；提供 OpenAI 兼容端点并支持空闲缩容到零；按 pod 分配换算 GPU-hours 生成 EUR 计费单。README 显示在 kind 上执行过准入、拒绝与计费验证，流式 SSE 端点有实测输出。技术栈为 Python 与 Go。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- cli/platform new-team 一条命令完成团队租户开通
- Kueue 准入控制共享 GPU 池，超配额请求在准入阶段被拒绝
- OpenAI 兼容端点，空闲时 scale-to-zero
- 按 pod 分配生成 per-team EUR 计费（GPU-hours 换算）

## 适用场景

- 多团队共享 GPU 集群时做自助式模型部署
- 为财务部门按团队归集 GPU 推理成本
- 用队列与配额替代静态配额来分配 GPU 容量

## 场景标签

`MLOps` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: **Self-service GPU inference on Kubernetes with per-team chargeback.**
> L21: |**Tenancy**|`cli/platform new-team` -> namespace, ResourceQuota, LimitRange, NetworkPolicy, LocalQueue|Onboarding 
> L23: |**Serving**|OpenAI-compatible endpoint, scale-to-zero on idle|Idle capacity costs nothing|
> L24: |**Chargeback**|Per-pod allocation -> GPU-hours -> EUR invoice|The part nobody has|

## 星数曲线

```mermaid
xychart-beta
    title "Tabish0007/Infer-broker 星数(近 4 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10"]
    y-axis "stars" 4 --> 8
    line [5, 6, 7, 7]
```

2026-12-05 5 → 2026-12-10 7（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `758fd0ad0286` · [字段定义](../../DATASET.md)*
