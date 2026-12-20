# AIPMAndy/goskill

⭐ 62 · Python · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/AIPMAndy/goskill) · [官网](https://github.com/AIPMAndy/goskill) · 个人维护 · 中文 README

**为 Claude Code/Codex 长任务提供目标驱动逐轮验收的执行 Skill**

GoSkill 是一个轻量 Python 库/OpenClaw Skill，把任务从一次性调用改为持续执行循环：先定义 goal 与 criteria，再在 max_hours/max_attempts 约束下反复执行、检查、重试，直到达标、超时或手动停止。提供 run() 返回原始结果、run_with_result() 返回含 success/status/attempts/criteria_report 的结构化对象，并内建状态追踪。README 明确边界为单机单进程，不做分布式调度与持久化恢复，定位为执行模式原型。安装用 pip install -e .，作者为个人开发者并附带付费咨询服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- goal + criteria + max_hours/max_attempts 的目标驱动执行循环
- run_with_result() 返回结构化验收报告（success/status/attempts/criteria_report）
- 内建 status 追踪尝试次数、运行时长与终态原因
- 同时提供 Python 装饰器/类两种用法与 SKILL.md 的 OpenClaw Skill 版本

## 适用场景

- 让 Claude Code/Codex 跑大规模重构等长任务不中途停下
- 给自动化流程加上明确的验收标准与重试
- 包装需要执行+校验+重试循环的分析任务

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L17: **长任务执行 Skill：先定成功标准再逐轮验收，让 Claude Code/Codex 跑完长任务不半途而废｜Goal-driven long-running agent tasks**
> L46: > **把任务从“一次性函数调用”变成“围绕目标持续推进，直到满足成功标准”。**
> L181: - **一个面向 OpenClaw / Agent workflow 的实验性封装**

## 星数曲线

```mermaid
xychart-beta
    title "AIPMAndy/goskill 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-12-18", "2026-12-20"]
    y-axis "stars" 61 --> 64
    line [63, 62, 62]
```

2026-11-21 63 → 2026-12-20 62（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `fd05df226287` · [字段定义](../../DATASET.md)*
