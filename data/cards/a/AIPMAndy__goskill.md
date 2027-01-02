# AIPMAndy/goskill

⭐ 62 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/AIPMAndy/goskill) · [官网](https://github.com/AIPMAndy/goskill) · 个人维护 · 中文 README

**给 Claude Code/Codex 等长任务先定标准再逐轮验收的 Skill**

GoSkill 是一个 Python 库兼 OpenClaw Skill，将任务从一次函数调用改为围绕 goal 与 criteria 的持续执行循环：未达标时继续尝试、检查、重试，直到满足成功标准、超时或手动停止。提供 run() 与 run_with_result() 两种返回方式，内建 status 追踪尝试次数、运行时长与终态原因。定位为单机、单进程的轻量 helper，不支持分布式调度、多节点编排与持久化恢复，自称是执行模式原型与实验性封装。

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
- run_with_result() 返回 success/status/attempts/criteria_report 结构化结果
- status 追踪当前 goal、尝试次数、运行时长与终态原因
- 同时提供 Python 装饰器/类方式与 OpenClaw Skill（SKILL.md）形式

## 适用场景

- 让 Claude Code/Codex 跑大规模重构这类长任务不半途而废
- 给自动化流程补上明确的验收标准与逐轮检查
- 包装需要执行+校验+重试的研究型/迭代型任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L17: **长任务执行 Skill：先定成功标准再逐轮验收，让 Claude Code/Codex 跑完长任务不半途而废｜Goal-driven long-running agent tasks**
> L181: - **一个面向 OpenClaw / Agent workflow 的实验性封装**
> L205: - SKILL.md — OpenClaw Skill 版本说明

## 星数曲线

```mermaid
xychart-beta
    title "AIPMAndy/goskill 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-18", "2027-01-02"]
    y-axis "stars" 61 --> 64
    line [63, 62, 62]
```

2026-12-04 63 → 2027-01-02 62（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `81c03244e451` · [字段定义](../../DATASET.md)*
