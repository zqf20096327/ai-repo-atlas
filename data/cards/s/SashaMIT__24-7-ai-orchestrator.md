# SashaMIT/24-7-ai-orchestrator

⭐ 82 · Shell · MIT · 推送 2026-12-28 · [GitHub](https://github.com/SashaMIT/24-7-ai-orchestrator) · 个人维护

**让 Claude Code 24/7 编排云端与本地模型的混合 AI 实验室蓝图**

一份搭建混合 AI 实验室的蓝图文档：以一个常驻 Claude Code 会话作为主导工程师，将构建、评审、测试等任务拆为槽位，云端 CLI 与自有硬件上的本地模型均可填充。规则包括双评审须来自不同 AI 家族、全量测试在本机运行、评审与测试通过前不合并，编排器经心跳与告警日志被唤醒并汇报进度。内容含设置指南（PDF）、三档预算方案、文档集与模板脚本。所有配置以示例实验室为具体案例，并给出小规模替代方案。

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

- 槽位化任务分配：云端 AI 与本地模型可互换填充构建/评审/设计角色
- 固定规则：评审者须来自与构建者不同的 AI 家族，评审+全量测试通过才合并
- 三档预算分层：从单台 Mac 起步到四台 DGX Spark 加两台 Mac Studio
- 经 15 分钟心跳与告警日志唤醒编排器，手机远程审批关键操作

## 适用场景

- 用自有硬件搭建全天候运行的 AI 编码流水线
- 把部分编码/评审工作从云端配额迁移到本地模型
- 从单台 Mac 起步逐步扩展多机 AI 实验室

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L1: # 24/7 AI Orchestrator
> L59: Every role in the lab is a slot, not a fixed product: each one can be filled by a cloud AI or by a model on your ow
> L96: 1. **Keep a Mac awake.** In Terminal: `sudo pmset -a sleep 0` and `sudo pmset -a autorestart 1`.

## 星数曲线

```mermaid
xychart-beta
    title "SashaMIT/24-7-ai-orchestrator 星数(近 9 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-04", "2026-12-09", "2026-12-13", "2026-12-15", "2026-12-19", "2026-12-27", "2026-12-30"]
    y-axis "stars" 70 --> 83
    line [71, 75, 76, 78, 79, 80, 81, 82, 82]
```

2026-12-01 71 → 2026-12-30 82（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `2ce0b4d40dec` · [字段定义](../../DATASET.md)*
