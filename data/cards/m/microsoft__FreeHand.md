# microsoft/FreeHand

⭐ 2,458 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/microsoft/FreeHand) · [官网](https://microsoft.github.io/FreeHand/) · 组织维护

**面向前沿模型的极简 coding agent 运行时：一条 bash 工具+自管上下文**

微软研究院 AgentOpt 系列中的 agent harness：给模型约 200 词的描述性提示、一个 bash 工具和可自编辑的上下文，并提供上下文、成本与时间的计量表；自动压缩默认关闭。提供终端、浏览器（freehand web）与桌面应用三种界面。README 报告在五个基准上得分最高且成本最低，但声明仅适用于前沿模型，较弱模型下传统 harness 表现更好。无沙箱，命令以用户权限直接执行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 约 200 词描述性提示 + 单一 bash 工具，超时与上下文由模型自行决定
- 计量表向模型展示上下文大小、token（含缓存）、成本与耗时
- 支持终端、浏览器与桌面应用界面，含会话恢复、撤销与模型切换
- 支持 OpenAI/Anthropic/Bedrock/Azure/Vertex 及任意 OpenAI 兼容 API

## 适用场景

- 搭配前沿模型在终端执行编码与自动化任务
- 需要一个不预设规则、让模型自主决策的 agent harness
- 在浏览器或桌面应用中延续终端里开始的会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L15: **An agent harness that leaves the decisions to the model.**
> L17: Freehand gives a frontier model a runtime description of about 200 words, one `bash` tool, and control over its own
> L209: Freehand is part of the **AgentOpt** series from Microsoft Research. Each project tackles one part of an agent sys

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/FreeHand 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 800 --> 2608
    line [950, 1701, 2458]
```

2026-12-04 950 → 2026-12-06 2,458（+1,508）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `022eafa4ff1a` · [字段定义](../../DATASET.md)*
