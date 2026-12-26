# BuFuuu/shiftgrid

⭐ 53 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/BuFuuu/shiftgrid) · [官网](https://blog.shiftgrid.net/) · 个人维护

**带人工监督的 agentic 渗透测试 harness，供 agent 按清单测试**

一个开源的 agentic 渗透测试 harness：用户将 agent 指向 shiftGRID 的本地 API，agent 据此获知测试范围、按 workflow.json 定义的阶段与清单逐项执行。工作循环包括步骤认领（focused 状态防止重复）、观察记录（≤200 词）、带时间戳的命令日志供操作者审计。提供人类用的 Web UI 与 agent 用的 API 两个端口，支持多 agent 并行与 planner/worker 角色分工， observations 与 notes 页作为项目级长期记忆。纯 Python 应用，无数据库与外部服务，MIT 许可。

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

- 面向 agent 的 API 与面向人类的 Web UI 共用同一后端
- workflow.json 驱动的阶段化工作流与全局清单，清单项含 passed/vulnerable/warning 等结果状态
- planner/worker 角色分工：planner 决策不运行工具，worker 单项测试并回报
- observations、notes.md 与 findings 列表提供过程可追溯性

## 适用场景

- 让 agent 在指定范围内按专业渗透测试清单执行测试
- 多 agent 并行测试同一项目且互不重复认领
- 需要审计 agent 每条命令的测试过程留痕

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L10: An open-source **harness** for agentic pentesting with human oversight. You point your agent (or agents) at shiftGR
> L55: shiftGRID runs on two local ports: a web UI for the human operator and an API for agents. Agents start at `/api/v1/

## 星数曲线

```mermaid
xychart-beta
    title "BuFuuu/shiftgrid 星数(近 6 点)"
    x-axis ["2026-12-13", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-22", "2026-12-26"]
    y-axis "stars" 45 --> 54
    line [46, 48, 50, 52, 53, 53]
```

2026-12-13 46 → 2026-12-26 53（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `6e91d32f3d2b` · [字段定义](../../DATASET.md)*
