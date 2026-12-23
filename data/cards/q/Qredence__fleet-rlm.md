# Qredence/fleet-rlm

⭐ 55 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Qredence/fleet-rlm) · [官网](https://docs.qredence.ai/fleet-rlm/overview) · 组织维护

**面向开发者的递归语言模型运行工作区**

Fleet-RLM 是运行递归语言模型的开源工作区：agent 在隔离的 Daytona 沙箱中编写并执行 Python，将任务部分委派给子 agent 并将其活动流式回传工作区。支持上传最大 100 MiB 的表格/CSV/Parquet/PDF/代码文件，进行数据检查与转换，生成图表、报告等可下载产物；会话可复开回看并续接；支持以 @skill 形式固定复用流程，用 Postgres 存储会话与记忆。执行基于 DSPy 的 dspy.RLM，部署依赖 Neon Postgres 与对象存储。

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

- 在 Daytona 隔离沙箱中执行 Python，并将任务委派给子 agent 流式回传
- 上传表格/CSV/Parquet/PDF 等文件（≤100 MiB）进行检查、转换并产出图表与报告
- 基于 DSPy 的 dspy.RLM 执行，会话与记忆由 Postgres 存储，产物存于对象存储
- 技能（如 @xlsx、@report-writing）可固定复用或从生成的 SKILL.md 安装

## 适用场景

- 上传数据文件后让 agent 检查缺失数据、绘制趋势并导出清洗结果
- 将长任务拆分给子 agent 并回看执行过程
- 沉淀可复用的技能与流程记忆供后续会话使用

## 场景标签

`数据分析` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: Fleet-RLM is an open-source workspace for running recursive language models on files, research, and code. The agent 
> L11: Fleet uses DSPy’s `dspy.RLM` for execution. Postgres stores sessions and memories, and private object storage keeps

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `de23d7a616b6` · [字段定义](../../DATASET.md)*
