# SashaMIT/24-7-ai-orchestrator

⭐ 81 · Shell · MIT · 推送 2026-12-19 · [GitHub](https://github.com/SashaMIT/24-7-ai-orchestrator) · 个人维护

**个人混合 AI 实验室蓝图：Claude Code 全天候调度云模型与本地模型**

一套以指南、模板与脚本形式提供的蓝图文档：由一个持续运行的 Claude Code 会话担任总控，将构建、两轮跨模型家族评审、设计与全量测试拆分为可由云端 AI 或本地硬件模型填充的槽位；通过心跳与告警日志唤醒调度器，合并前须通过双评审与本地测试。给出三档预算配置（单机起步到多机实验室），附 PDF 指南、文档目录与本地推理引擎选型说明。限制：定位为蓝图而非可直接安装的软件。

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

- 槽位化任务分配：云端与本地模型可互换填充构建/评审/设计角色
- 评审者必须来自不同 AI 家族、合并前双评审加本地全量测试的门禁规则
- 三档预算阶梯：单 Mac 起步，逐步增加 GPU 机器与评审家族
- 心跳与告警日志驱动的 24/7 调度，手机远程审批

## 适用场景

- 想用闲置 Mac 和 GPU 搭建 24 小时运行的 AI 编码流水线
- 把部分编码/评审工作从云模型迁移到本地模型降低配额消耗
- 参考多模型交叉评审的流水线设计规范

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: An AI coding assistant that waits for you to type is idle most of the day, and one that checks its own work lets its
> L12: Two PDF guides sit beside the docs:
> L104: ## The docs

## 星数曲线

```mermaid
xychart-beta
    title "SashaMIT/24-7-ai-orchestrator 星数(近 9 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-09", "2026-12-13", "2026-12-15", "2026-12-19", "2026-12-22"]
    y-axis "stars" 45 --> 84
    line [48, 71, 75, 76, 78, 79, 80, 81, 81]
```

2026-11-29 48 → 2026-12-22 81（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `f5a7be605f1a` · [字段定义](../../DATASET.md)*
