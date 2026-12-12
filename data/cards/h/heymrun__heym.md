# heymrun/heym

⭐ 2,058 · Python · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/heymrun/heym) · [官网](https://heym.run) · 个人维护

**自托管的 agentic 系统运行时与编排平台，含人工审核检查点**

Heym 是一个自托管运行时与平台，用于在其基础设施上构建、编排、运行、观测、评估和控制 agentic 系统。工作流图由运行时执行，协调依赖与并行任务，记录执行历史，支持人工审核检查点、重试与模型成本追踪。可视化画布编排 agent 与确定性步骤，也可通过 AI 助手从自然语言生成工作流；同一工作流可经 REST、SSE、MCP、定时与事件触发调用。本地运行需 Bun、Python 3.11+、UV 与 Docker。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 agent 编排：编排器调用命名子 agent 与子工作流，可并发执行
- 人工审核检查点：暂停执行并在人工决策后从快照恢复
- 观测能力：执行历史、traces、token/延迟/成本统计、OpenTelemetry 导出
- 工作流可发布为 REST/SSE/MCP 工具与 Portal 聊天界面

## 适用场景

- 在自有基础设施上运行多 agent 工作流并保留人工审核环节
- 跨模型进行可复现的 prompt 评估与成本对比
- 将工作流发布为 MCP 工具供 Claude/ChatGPT/Cursor 调用
- 用 Playwright 与编码 agent 自动化浏览器与代码仓库任务

## 场景标签

`多智能体` `浏览器自动化` `编码 Agent` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L7:  Heym is a self-hosted runtime and platform for building, orchestrating, running, observing, evaluating, and control
> L45: **Build → Orchestrate → Run → Observe → Evaluate → Control → Expose**
> L57: |**Expose**|Serve workflows through REST, SSE streaming, MCP tools, and Portal chat interfaces, or connect their re

## 星数曲线

```mermaid
xychart-beta
    title "heymrun/heym 星数(近 24 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 1594 --> 2100
    line [1636, 1669, 1671, 1687, 1738, 1765, 1789, 1817, 1824, 1844, 1856, 1833, 1842, 1849, 1803, 1847, 1946, 2003, 2030, 2013, 2012, 2009, 2040, 2058]
```

2026-11-13 1,636 → 2026-12-12 2,058（+422）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `675f9874e332` · [字段定义](../../DATASET.md)*
