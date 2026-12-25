# Qredence/fleet-rlm

⭐ 55 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Qredence/fleet-rlm) · [官网](https://docs.qredence.ai/fleet-rlm/overview) · 组织维护

**在隔离沙箱中对文件运行递归语言模型的开源工作台**

面向需要在自有文件、研究与代码上运行递归语言模型（RLM）的用户：Agent 在 Daytona 隔离沙箱中编写并执行 Python，将任务分派给子代理，并流式回传每一步。构建于 Recursive Language Models 与 DSPy 的 dspy.RLM 之上，支持上传最大 100 MiB 的表格、PDF、Office 文档与代码，跨线程共享项目资源，捆绑技能（如 @xlsx、@report-writing），并可用 DSPy 调优记忆与提示。部署需 Python 3.13/3.14、Node.js/pnpm、Neon Postgres 及 Daytona 与 LLM API key；0.16.0 之后版本可从 PyPI 安装。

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

- 在 Daytona 沙箱中编写并执行 Python，子代理分工，全程流式可见
- 支持上传 100 MiB 以内的表格/PDF/Office/代码文件并下载产物
- 项目跨线程共享源、结果与知识，可安装自定义技能
- 通过 DSPy 的 dspy.RLM 实现记忆管理、提示优化与评测

## 适用场景

- 上传销售表格让 Agent 清洗缺失数据、绘制趋势并导出结果
- 让模型处理超出其上下文窗口的超大文件集
- 在隔离沙箱中让 Agent 对自己的代码做分析
- 跨多个线程沉淀共享的项目知识与记忆

## 场景标签

`文档解析` `数据分析` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L17: The agent writes and runs Python in an isolated Daytona sandbox, hands parts of a task to subagents, and streams ev
> L82: A React workspace talks to a FastAPI backend, which runs `dspy.RLM` against a Daytona sandbox. Postgres and object 

## 星数曲线

```mermaid
xychart-beta
    title "Qredence/fleet-rlm 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-10", "2026-12-25"]
    y-axis "stars" 53 --> 56
    line [54, 55, 55]
```

2026-11-26 54 → 2026-12-25 55（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `3bbe277b6d57` · [字段定义](../../DATASET.md)*
