# google/lightflow

⭐ 39 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/google/lightflow) · [官网](https://google.github.io/lightflow/) · 组织维护

**给 AI agent 的本地 DAG 工作流编译与执行引擎**

Lightflow 将 SKILL.md 类散文式清单替换为可执行的 DAG 清单（lightflow.yaml）：机械步骤封装为 python_action，人工/主 agent 签核为 operator_action 检查点（exit 2 挂起进程后可跨进程恢复），长等待用 polling_policy，隔离子代理用 subagent_action，循环用 repeat_until 静态展开。状态存于本地 passport.json 附加式台账，失败后 resume 只重跑失败子图。纯 Python 包，无服务端或守护进程，不支持分布式多机执行与多用户共享状态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- operator_action 检查点：exit 2 挂起、JSON Schema 签核、跨 CLI 调用恢复
- passport.json 附加式本地状态账本，resume 仅重跑失败子图
- subagent_action 提供受控上下文与 toolset（READ_WRITE/READ_ONLY/NONE）
- pre-1.0 基准报告：相对散文清单减少 18% turns、23% tokens、21% 时间

## 适用场景

- 把 agent skill 的多步骤流程固化为可校验、可恢复的 DAG
- 需要人工在中间步骤审批后再继续的自动化任务
- 带副作用的多阶段流程需要安全重试与审计记录

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L1: # Lightflow: Deterministic DAG Workflow Engine for Python and AI Agents
> L5: Agent skills (`SKILL.md`) are typically written as prose checklists: run a query, analyze the output, ask the user t
> L7: **Lightflow** replaces the prose checklist with an executable DAG (`lightflow.yaml`). Mechanical steps become Python

## 星数曲线

```mermaid
xychart-beta
    title "google/lightflow 星数(近 11 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-12-05", "2026-12-12", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 17 --> 41
    line [19, 20, 21, 22, 25, 27, 31, 35, 37, 39, 39]
```

2026-11-26 19 → 2026-12-25 39（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `897f28c555d2` · [字段定义](../../DATASET.md)*
