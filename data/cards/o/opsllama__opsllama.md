# opsllama/opsllama

⭐ 27 · Go · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/opsllama/opsllama) · [官网](https://opsllama.ai) · 组织维护

**SRE/平台工程师的本地模型 K8s/AWS 事故诊断 CLI**

面向 SRE 与平台工程师的 Go CLI：以本地或自托管模型（Ollama/vLLM/llama.cpp 后端）驱动调查 Kubernetes 与 AWS 事故。模型仅能通过类型化只读 API 工具读取节点、工作负载、事件、指标与日志，可启用 Prometheus、Datadog、New Relic 等 AWS 数据源；每次运行以 schema 校验的报告结束，每条结论引用产生它的工具调用，并向 stderr 或审计文件写 JSONL 事件。默认禁止 shell 执行，写操作（rollout restart/undo、Helm rollback）需显式开启并限定 namespace；二进制内置策略阻止托管云 LLM API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型自主选择工具调用的调查循环，结论逐条溯源到工具调用
- 只读默认与 namespace 限定的恢复动作安全模型
- 本地优先：二进制内无托管云 LLM API 客户端，CI 校验
- doctor 子命令预检 Ollama 可达性、模型工具调用与 RBAC

## 适用场景

- 排查 'payments 命名空间为什么 pod 在崩溃' 类集群事故
- 在隔离环境下用本地模型做 incident investigation
- 需要每条诊断结论可审计、可溯源的运维场景
- 笔记本、堡垒机、CI runner 或集群内 pod 中运行诊断

## 场景标签

 · 领域:DevOps/Kubernetes 运维诊断

## 证据(README 行号)

> L5: **opsllama** is a Go CLI for SREs and platform engineers that investigates Kubernetes and AWS incidents with a local
> L23: 1. Reads nodes, workloads, events, metrics and logs through typed API clients for Kubernetes and, if you enable the
> L116: The run ends with a report: a status, a summary, the evidence with the tool that produced each item, open hypothes

## 星数曲线

```mermaid
xychart-beta
    title "opsllama/opsllama 星数(近 7 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-25", "2026-12-30", "2027-01-01"]
    y-axis "stars" 20 --> 28
    line [21, 23, 24, 25, 26, 27, 27]
```

2026-12-10 21 → 2027-01-01 27（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `ce266bd5e396` · [字段定义](../../DATASET.md)*
