# NVIDIA/NOCA

⭐ 2,113 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/NVIDIA/NOCA) · [官网](https://docs.nvidia.com/noca/docs/overview) · 组织维护

**面向研究者的计算机使用 Agent 实验工具包与 CLI**

NOCA 是 NVIDIA-Labs 发布的实验性工具包，供研究者在隔离目标机上研究 AI agent 的安全计算机使用：CLI（Go）创建并管理 VM 与 agent 沙箱、路由模型请求、监控任务；Python agent 基于 Pydantic AI 构建，含 planner/executor/assessor 三种角色，通过 computer、browser、terminal 工具操作目标 VM。目标机（Multipass 或 SSH 接入的自有机器）与 agent 沙箱分离，工具审批、执行事件与结果均可检视。不捆绑模型权重，规划与执行角色可配置不同的 OpenAI 兼容端点，支持 MCP 服务器工具与无模型的 Lite 模式。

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

- CLI 一终端管理多台 VM 与沙箱并并行运行任务
- planner/executor/assessor 三角色可配置不同模型端点
- 沙箱与目标机分离，凭据不经沙箱，支持工具审批与输入反馈
- 支持 MCP 服务器接入工具与无模型的 Lite 模式

## 适用场景

- 研究沙箱策略与工具审批如何约束 agent 行为
- 对比不同模型在规划与执行角色上的表现
- 检视 recorded actions 与中间状态分析 agent 失败案例

## 场景标签

`Agent 框架` `多智能体` `GUI 自动化` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L19: **NOCA** is an experimental toolkit for researchers studying secure computer use by AI agents across desktop applic
> L42: |**CLI** (Go)|Creates and manages VMs and agent sandboxes, routes model requests, and starts and monitors tasks.|CL
> L72: - **Model configuration:** planning and execution roles can use different OpenAI-compatible endpoints. The assessor

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/NOCA 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-21"]
    y-axis "stars" 505 --> 2259
    line [651, 2113]
```

2026-12-20 651 → 2026-12-21 2,113（+1,462）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `1d4b971ea615` · [字段定义](../../DATASET.md)*
