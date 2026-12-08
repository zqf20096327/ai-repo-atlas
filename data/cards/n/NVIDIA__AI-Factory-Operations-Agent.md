# NVIDIA/AI-Factory-Operations-Agent

⭐ 53 · TypeScript · Apache-2.0 · 推送 2026-11-30 · [GitHub](https://github.com/NVIDIA/AI-Factory-Operations-Agent) · [官网](https://nvidia.github.io/AI-Factory-Operations-Agent/) · 组织维护

**面向 AI 工厂运维的集群问题调查 agent 部署蓝图**

NVIDIA 官方 blueprint，基于 NemoClaw 构建可扩展的运维 agent 框架，通过 Helm 部署到 Kubernetes。各专项 agent 跨集群系统收集并关联证据，生成根因摘要并推荐下一步操作，工作流受治理且可审计。支持只读 Kubernetes 检查、Prometheus/VictoriaMetrics 查询与 Grafana 面板、Slurm 作业根因分析及沙箱命令执行。提供 Browser UI、HTTP API、mosaic CLI 与 MCP 桥四种接口；早期访问阶段镜像需申请 NGC 私有仓库邀请。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多模块工具集：Kubernetes、可观测性、Slurm、Base Command Manager
- 浏览器与 MCP 客户端不接触集群凭证，凭证按模块显式配置
- 提供 HTTP API、CLI 与 MCP 桥，可被编码 agent 调用
- 沙箱命令执行与可审计的 agent 工作流

## 适用场景

- 收到 NCCL 性能告警后自动调查并验证恢复
- 从调度器与日志证据分析 Slurm 作业根因
- 通过 API/CLI 在运维自动化脚本中发起运维问答

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: Deploy specialized AI agents to investigate cluster issues and streamline governed AI factory operations.
> L12: AI Factory Operations Agent is an NVIDIA blueprint for deploying an extensible agentic operations framework built w
> L63: |Browser UI|Cluster operators|Interactive chat, dashboards, and enabled operational workflows.|

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/AI-Factory-Operations-Agent 星数(近 14 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-16", "2026-11-20", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 26 --> 55
    line [28, 37, 38, 41, 43, 45, 46, 47, 48, 49, 51, 52, 53, 53]
```

2026-11-07 28 → 2026-12-08 53（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `a28933279ea7` · [字段定义](../../DATASET.md)*
