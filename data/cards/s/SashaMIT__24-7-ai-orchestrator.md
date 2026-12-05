# SashaMIT/24-7-ai-orchestrator

⭐ 76 · Shell · MIT · 推送 2026-12-04 · [GitHub](https://github.com/SashaMIT/24-7-ai-orchestrator) · 个人维护

**用 Claude Code 全天候调度云端与本地模型的混合 AI 实验室蓝图**

一套以文档、模板与脚本组成的蓝图，指导用户搭建一个由 Claude Code 会话作为全天生成的编排者、将任务槽位分配给云端 AI 或自有硬件上本地模型的混合实验室。每个角色（构建、双重评审、测试）都是可由云端或本地模型填充的槽位；合并前需通过两个不同模型家族的评审与本地完整测试。提供三档预算方案（从单台 Mac 到 DGX Spark + Mac Studio 阵容）、心跳唤醒机制与 15 分钟报告流程。内容以 PDF 指南与 docs/ 目录文档交付，属于模式与规格说明而非可安装软件包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任务槽位化：构建/评审/测试可任选云端或本地模型填充
- 双评审规则：评审者须来自与构建者不同的 AI 家族
- 心跳每 15 分钟唤醒编排者并处理告警日志
- 三档预算方案从单台 Mac 起步，本地机器承担全部完整测试

## 适用场景

- 从零搭建一个 24/7 自动化 AI 编码实验室
- 把部分编码/评审/测试任务迁移到自有硬件上的本地模型
- 通过手机远程审批实验室的关键决策

## 场景标签

`编码 Agent` `Agent 框架` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L3: An AI coding assistant that waits for you to type is idle most of the day, and one that checks its own work lets its
> L12: Two PDF guides sit beside the docs:
> L14: - **simple-guide.pdf**: the 7-page overview, for anyone.

## 星数曲线

```mermaid
xychart-beta
    title "SashaMIT/24-7-ai-orchestrator 星数(近 5 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05"]
    y-axis "stars" 46 --> 78
    line [48, 71, 75, 76, 76]
```

2026-11-29 48 → 2026-12-05 76（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `0d3c0e4bfb53` · [字段定义](../../DATASET.md)*
