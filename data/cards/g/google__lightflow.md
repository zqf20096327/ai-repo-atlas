# google/lightflow

⭐ 39 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/google/lightflow) · [官网](https://google.github.io/lightflow/) · 组织维护

**面向 AI agent 的本地 DAG 工作流编译与执行引擎**

Python 实现的本地优先 DAG 工作流引擎，将 prose 式 SKILL.md 清单转为可执行的 lightflow.yaml 清单：机械步骤为 python_action，人工/主 agent 审批为 operator_action 检查点（exit 2 挂起、CLI resume 续跑），并支持 polling_policy、subagent_action 与有界 repeat_until 循环。状态存于本地 passport.json，支持仅重跑失败子图的恢复。无服务端与守护进程，依赖 PyYAML 与 jsonschema。定位为 agent 技能与 CLI 驱动的工作流基础设施，不含分布式执行与多用户共享状态。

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

- operator_action 检查点：进程挂起（exit 2）、打印 JSON Schema 与 resume 命令
- passport.json 追加式状态账本，resume 仅重跑失败子图
- subagent_action 隔离子代理：可控上下文、toolset 与 JSON Schema 校验
- repeat_until 循环在编译期静态展开为无环 DAG

## 适用场景

- 为 agent 技能中多步有副作用的流程定义可执行的 DAG
- 在关键步骤暂停等待人工审批后再继续执行
- 失败的 stage 只重跑该子图，避免重复副作用

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L1: # Lightflow: Deterministic DAG Workflow Engine for Python and AI Agents
> L7: **Lightflow** replaces the prose checklist with an executable DAG (`lightflow.yaml`). Mechanical steps become Python

## 星数曲线

```mermaid
xychart-beta
    title "google/lightflow 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-11-28", "2026-12-05", "2026-12-12", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 17 --> 41
    line [19, 20, 21, 22, 25, 27, 31, 35, 37, 39]
```

2026-11-25 19 → 2026-12-24 39（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `1d1d40cb191e` · [字段定义](../../DATASET.md)*
