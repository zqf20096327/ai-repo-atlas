# Qredence/fleet-rlm

⭐ 55 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/Qredence/fleet-rlm) · [官网](https://docs.qredence.ai/fleet-rlm/overview) · 组织维护

**在沙箱中运行递归语言模型处理文件与代码的工作区**

Fleet-RLM 是运行递归语言模型（RLM）的开源工作区：agent 在 Daytona 隔离沙箱中编写并执行 Python，将任务分派给子 agent 并把活动流回工作区。支持上传最大 100 MiB 的表格、CSV、Parquet、PDF 与代码文件，可生成图表、报告等可下载产物；会话可回放并续接；支持钉选/安装技能与过程记忆复用。执行基于 DSPy 的 dspy.RLM，后端 Python/uv，前端 Node/pnpm，Postgres 存储会话与记忆。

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

- Daytona 隔离沙箱中的 Python 执行与子 agent 任务分派
- 基于 DSPy dspy.RLM 的递归语言模型执行
- 上传文件（CSV/Parquet/PDF 等，≤100 MiB）并生成图表与报告产物
- 会话可回放续接，支持技能（@xlsx 等）与过程记忆复用

## 适用场景

- 上传电子表格让 AI 检查缺失数据、绘制趋势并导出清洗结果
- 需要沙箱隔离执行代码的数据与研究任务
- 将任务拆解给子 agent 并追踪执行过程

## 场景标签

`数据分析` `多智能体` `编码 Agent` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L3: Fleet-RLM is an open-source workspace for running recursive language models on files, research, and code. The agent 
> L11: Fleet uses DSPy’s `dspy.RLM` for execution. Postgres stores sessions and memories, and private object storage keeps

## 星数曲线

```mermaid
xychart-beta
    title "Qredence/fleet-rlm 星数(近 3 点)"
    x-axis ["2026-11-13", "2026-12-10", "2026-12-12"]
    y-axis "stars" 53 --> 56
    line [54, 55, 55]
```

2026-11-13 54 → 2026-12-12 55（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `deb79c6bb28c` · [字段定义](../../DATASET.md)*
