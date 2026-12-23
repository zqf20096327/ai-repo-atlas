# Qredence/fleet-rlm

⭐ 55 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Qredence/fleet-rlm) · [官网](https://docs.qredence.ai/fleet-rlm/overview) · 组织维护

**在沙箱中递归运行语言模型处理文件与代码的工作台**

面向开发者的开源工作区，用于在自有文件、研究与代码上运行递归语言模型（RLM）。Agent 在 Daytona 隔离沙箱中编写并运行 Python，将任务分派给子代理，并实时流式展示每一步。基于 Recursive Language Models 与 DSPy 的 dspy.RLM 构建。支持上传至 100 MiB 的表格、PDF、Office 文档与代码，通过项目在线程间共享来源与结果，可固定内置技能（如 @xlsx）或安装自定义技能，并用 DSPy 审阅记忆与调优提示词。需 Python 3.13/3.14、Node.js、Neon Postgres 及 Daytona 与 LLM API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在 Daytona 隔离沙箱中编写并执行 Python，实时流式展示过程
- 将任务分派给子代理的递归语言模型运行机制
- 上传 100 MiB 以内的表格/PDF/Office/代码并下载图表与报告
- 固定或安装技能，并用 DSPy 审阅记忆与调优提示词

## 适用场景

- 上传表格让 AI 检查缺失数据、绘制趋势图并导出清洗结果
- 处理超出单模型上下文窗口的超大文件集
- 在项目内跨线程共享文件、结果与知识
- 对 RLM 的记忆和提示词做审阅与优化

## 场景标签

`编码 Agent` `数据分析` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3:  An open-source workspace for running recursive language models on your files, research, and code.
> L17: The agent writes and runs Python in an isolated Daytona sandbox, hands parts of a task to subagents, and streams ev
> L79: A React workspace talks to a FastAPI backend, which runs `dspy.RLM` against a Daytona sandbox. Postgres and object 

## 星数曲线

```mermaid
xychart-beta
    title "Qredence/fleet-rlm 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-10", "2026-12-23"]
    y-axis "stars" 53 --> 56
    line [54, 55, 55]
```

2026-11-24 54 → 2026-12-23 55（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `a53395e8b07b` · [字段定义](../../DATASET.md)*
