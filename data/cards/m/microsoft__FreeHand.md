# microsoft/FreeHand

⭐ 9,395 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/microsoft/FreeHand) · [官网](https://microsoft.github.io/FreeHand/) · 组织维护 · 中文 README

**面向前沿模型的极简 agent harness：一个 bash 工具让模型自主决策**

微软研究院 AgentOpt 系列中的 agent harness：给模型约 200 词的描述性运行时提示、一个 bash 工具、模型自管的上下文，以及显示上下文/cost/时间的仪表。提供终端 CLI、浏览器界面（freehand web）与桌面应用（beta），支持会话续接、流式输出、撤销、模型切换与 HTML 导出，并通过 ACP v1 暴露给编辑器。文档明确其无沙箱、无审批提示，命令以用户权限运行；README 说明用较弱模型时传统 harness 得分更高。支持 macOS/Linux（WSL2），Windows 原生版标注 coming soon。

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

- 一个 bash 工具加约 200 词提示，超时/上下文管理等决策交由模型
- 模型每轮可见自己的仪表：上下文大小、token、cost 与耗时
- 终端/浏览器/桌面三端界面，会话续接、撤销、模型切换、HTML 导出
- 通过 ACP v1 向编辑器等本地客户端暴露同一 agent

## 适用场景

- 搭配前沿模型在终端完成代码任务（如修复失败测试）
- 在桌面应用中并排查看文件、变更、Git 与对话
- 通过 OpenAI 兼容 API 或 LiteLLM 网关接入自有模型
- 复现论文中的五项基准评测

## 场景标签

`编码 Agent` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L18: **An agent harness that leaves the decisions to the model.**
> L213: Freehand is part of the **AgentOpt** series from Microsoft Research. Each project tackles one part of an agent sys
> L222: |**Freehand** (this repo)|An agent harness that leaves the decisions to the model|arXiv|Code|Project page|

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/FreeHand 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 106 --> 10239
    line [950, 1701, 2458, 3388, 6184, 9395]
```

2026-12-04 950 → 2026-12-10 9,395（+8,445）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `5bb1e214389c` · [字段定义](../../DATASET.md)*
