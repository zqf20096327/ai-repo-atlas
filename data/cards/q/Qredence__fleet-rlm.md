# Qredence/fleet-rlm

⭐ 55 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Qredence/fleet-rlm) · [官网](https://docs.qredence.ai/fleet-rlm/overview) · 组织维护

**在隔离沙箱中运行递归语言模型处理文件与代码的开源工作区**

基于 DSPy `dspy.RLM` 构建的递归语言模型工作区：Agent 在 Daytona 沙箱中编写并运行 Python，将任务拆分给子代理，并流式回显每一步。支持上传最大 100 MiB 的表格、PDF、Office 文档与代码，以项目组织线程并共享来源、结果与 Skills，可通过 `/` 调用内置技能（如 `/xlsx`、`/report-writing`），用 DSPy 调优提示词。架构为 React 前端 + FastAPI 后端，Postgres 与对象存储持久化线程、记忆和文件。安装依赖 uv、Neon Postgres 与 Daytona API key。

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

- Agent 在 Daytona 隔离沙箱中编写并运行 Python
- 子代理拆分任务并流式展示执行过程
- 项目级共享 Skills 与记忆，支持 DSPy 提示词优化
- 支持上传最大 100 MiB 的表格、PDF、Office 文档与代码

## 适用场景

- 上传电子表格让 Agent 清洗数据、绘制图表并导出结果
- 对超出单模型上下文窗口的大规模文件集执行分析任务
- 用项目组织多个线程，沉淀可复用的技能与知识

## 场景标签

`提示工程` `数据分析` · 领域:Agent 开发

## 证据(README 行号)

> L3:  An open-source workspace for running recursive language models on your files, research, and code.
> L19: The agent writes and runs Python in an isolated Daytona sandbox, hands parts of a task to subagents, and streams ev
> L94: A React workspace talks to a FastAPI backend, which runs `dspy.RLM` against a Daytona sandbox. Postgres and object 

## 星数曲线

```mermaid
xychart-beta
    title "Qredence/fleet-rlm 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-10", "2027-01-01"]
    y-axis "stars" 53 --> 56
    line [54, 55, 55]
```

2026-12-03 54 → 2027-01-01 55（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `148116ee8151` · [字段定义](../../DATASET.md)*
