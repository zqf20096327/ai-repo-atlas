# VibOpsai/vibops-mcp

⭐ 19 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/VibOpsai/vibops-mcp) · [官网](https://vibops.ai) · 组织维护

**连接 AI 助手与 VibOps 的 MCP 服务器，管理 GPU 基础设施与 Agent FinOps**

VibOps 的 MCP 服务器：通过 Model Context Protocol 把 AI 客户端（Claude Desktop、Cursor 等）接入 VibOps 实例，暴露 117 个工具，覆盖部署（git clone、容器构建、Helm/kubectl、Slurm 作业）、运维（扩缩容、Proxmox/vSphere/Xen Orchestra 虚拟机管理、GPU 异常处置）、观测（GPU 利用率、成本估算）、治理（SOC 2/RGPD 报告、HMAC 审计链）、FinOps（按 agent 成本追踪、预算硬限 429、模型访问规则）等。需配置 VIBOPS_URL 与 VIBOPS_TOKEN 环境变量，所有操作经用户自己的 VibOps 实例执行并记录审计日志。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 117 个 MCP 工具覆盖部署、运维、观测、治理、FinOps 五类操作
- 按 agent 的 GPU 成本追踪与预算管控（80% 软告警、100% 硬阻断）
- 管理 Proxmox/vSphere/Xen Orchestra 虚拟机及 VMware→XCP-ng V2V 迁移
- LLM-as-judge 评估与 SOC 2/RGPD/HIPAA 合规报告生成

## 适用场景

- 通过对话式 AI 客户端部署和管理 GPU 集群上的模型
- 为多个 AI agent 设置预算限额并追踪各自成本
- 在统一界面下管理 Proxmox/vSphere/XCP-ng 虚拟机和备份迁移
- 生成合规报告并核验不可变审计链完整性

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L8: The MCP server for **VibOps — The AI Infrastructure Engine**. From code to GPU in one conversation.
> L16: `vibops-mcp` connects your AI assistant to VibOps — the engine that clones, builds, deploys, scales, monitors, fixe
> L200: The missing layer between your AI agents and your GPU fleet. Works with any framework (n8n, LangChain, CrewAI, Dif

## 星数曲线

```mermaid
xychart-beta
    title "VibOpsai/vibops-mcp 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-16", "2026-12-26"]
    y-axis "stars" 18 --> 21
    line [20, 19, 19]
```

2026-11-27 20 → 2026-12-26 19（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `27d46d16c227` · [字段定义](../../DATASET.md)*
