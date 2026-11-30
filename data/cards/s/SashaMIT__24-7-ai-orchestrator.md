# SashaMIT/24-7-ai-orchestrator

⭐ 71 · Shell · MIT · 推送 2026-11-29 · [GitHub](https://github.com/SashaMIT/24-7-ai-orchestrator) · 个人维护

**混合 AI 实验室蓝图：Claude Code 24/7 调度云端与本地模型协作开发**

一份可复现的部署蓝图（PDF 指南 + docs + 脚本模板），描述由一个常驻 Claude Code 会话担任「首席工程师」的混合实验室：任务以槽位分配给云端 AI 或本地机器上的模型，构建、双评审、全量测试分别可由不同 AI 家族或本地硬件（DGX Spark、Mac Studio、Linux 主机）承担，心跳每 15 分钟与告警日志唤醒编排器，未经双评审与本地测试通过不合入。给出三档预算配置从一台 Mac 起步；需持有相应云服务的订阅与本地硬件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 槽位化角色设计：构建/评审/测试均可替换为云端或本地模型
- 跨 AI 家族双评审规则与本地全量测试门禁
- 15 分钟心跳 + 告警日志驱动的 24/7 编排
- 三档预算配置，从单台 Mac 起步扩展

## 适用场景

- 用本地硬件降低云端 AI 编码的 token 消耗
- 搭建多模型互相评审的自动化开发流水线
- 在家庭实验室里长期运行自动化构建与测试

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: An AI coding assistant that waits for you to type is idle most of the day, and one that checks its own work lets its
> L57: Every role in the lab is a slot, not a fixed product: each one can be filled by a cloud AI or by a model on your ow
> L61: |**Orchestrator**|Claude Code: Claude Opus 5.5, high effort||Plans, writes specs, assigns jobs, checks results, mer

## 星数曲线

```mermaid
xychart-beta
    title "SashaMIT/24-7-ai-orchestrator 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-11-30"]
    y-axis "stars" 46 --> 73
    line [48, 71]
```

2026-11-29 48 → 2026-11-30 71（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `4fa56f26e903` · [字段定义](../../DATASET.md)*
