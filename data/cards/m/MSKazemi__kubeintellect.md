# MSKazemi/kubeintellect

⭐ 42 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/MSKazemi/kubeintellect) · [官网](https://kubeintellect.com) · 个人维护

**Kubernetes 的对话式 AI SRE：诊断根因并经审批执行修复**

KubeIntellect 是开源的 LLM 编排多代理框架，定位为 Kubernetes 运维（SRE）助手：以自然语言提问，分发到 pod、指标、日志、事件子代理，实时查询 kubectl、Prometheus（PromQL）与 Loki（LogQL），关联证据后给出根因解释。任何变更操作（scale/restart/delete）暂停等待明确的人工审批，并有 RBAC（admin/operator/readonly）控制。需 OpenAI 或 Azure OpenAI API key 与 Python 3.12+。仓库含 v1–v4 四代实现，v4 为当前支持版本；作者自述社区尚小，仅列出一名实际采用者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 只读查询立即执行，变更操作需人工审批并受 RBAC 限制
- 协调器分发到 pod/metrics/logs/events 子代理，关联 kubectl、Prometheus、Loki 证据
- 提供 Docker 镜像（GHCR 与 Docker Hub，含 sigstore 签名证明与 SBOM）、PyPI 包与 `kq` CLI 客户端
- 仓库包含 v1–v4 四代架构，v1 为论文所述架构，v4 为当前支持版本

## 适用场景

- 事故响应：用自然语言询问 pod 崩溃原因并得到根因分析
- 对话式探查集群状态、重启次数、资源压力与 PromQL/LogQL 结果
- 带审批门的扩缩容、重启、删除等受控运维操作
- 通过 init 向导部署故障 pod 场景做学习练习

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L32: KubeIntellect is an open-source, LLM-orchestrated multi-agent framework — **the human-governed AI SRE for Kubernete
> L44: - **KubeIntellect is an open-source framework for conversational, natural-language Kubernetes operations** — root-c

## 星数曲线

```mermaid
xychart-beta
    title "MSKazemi/kubeintellect 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-26"]
    y-axis "stars" 38 --> 43
    line [39, 40, 41, 42, 42]
```

2026-11-27 39 → 2026-12-26 42（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `29f780f30022` · [字段定义](../../DATASET.md)*
