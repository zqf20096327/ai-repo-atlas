# Qredence/fleet-rlm

⭐ 55 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Qredence/fleet-rlm) · [官网](https://docs.qredence.ai/fleet-rlm/overview) · 组织维护

**在沙箱中对文件运行递归语言模型的 Agent 工作区**

开源自托管工作区，用于对用户文件、研究与代码运行递归语言模型（RLM）。Agent 在隔离的 Daytona 沙箱中编写并执行 Python，可将任务分派给子代理并流式回传每步过程；基于 DSPy 的 dspy.RLM 构建。支持上传最大 100 MiB 的表格、PDF、Office 文档与代码，提供跨线程共享的项目上下文、斜杠命令技能（如 /xlsx）、记忆管理，并可用 DSPy 调优提示词。安装依赖 uv、Neon Postgres 18 与对象存储，需 Daytona 与 LLM 提供商的 API key；也提供 web 应用打包。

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

- 在 Daytona 隔离沙箱中编写并运行 Python，实时流式回传
- 任务可分派给子代理，基于 DSPy dspy.RLM 递归调用
- 支持上传 100 MiB 内表格/PDF/Office/代码，导出图表与报告
- 提供可安装的技能系统与 DSPy 提示词调优

## 适用场景

- 上传表格让 agent 清洗数据并生成趋势图表
- 对超出模型上下文窗口的大规模文件运行递归分解任务
- 在隔离沙箱中让 agent 分析代码与文档

## 场景标签

`Agent 框架` `编码 Agent` `数据分析` `文档问答` · 领域:Agent 开发

## 证据(README 行号)

> L3:  An open-source workspace for running recursive language models on your files, research, and code.
> L19: The agent writes and runs Python in an isolated Daytona sandbox, hands parts of a task to subagents, and streams ev
> L93: A React workspace talks to a FastAPI backend, which runs `dspy.RLM` against a Daytona sandbox. Postgres and object 

## 星数曲线

```mermaid
xychart-beta
    title "Qredence/fleet-rlm 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-10", "2026-12-26"]
    y-axis "stars" 53 --> 56
    line [54, 55, 55]
```

2026-11-27 54 → 2026-12-26 55（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `c484648737d7` · [字段定义](../../DATASET.md)*
