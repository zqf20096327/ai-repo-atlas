# google/lightflow

⭐ 41 · Python · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/google/lightflow) · [官网](https://google.github.io/lightflow/) · 组织维护

**为 AI agent 提供可执行 DAG 工作流的本地编译与执行引擎**

面向编写 agent skills 的开发者的 Python 包（lightflow-dag）：把散文式 SKILL.md 清单编译为可执行 DAG 清单（lightflow.yaml），机械步骤用 python_action、人工/主 agent 审批用 operator_action 检查点（exit 2 挂起进程并打印 resume 命令）、外部等待用 polling_policy、隔离子代理用 subagent_action、有界循环用 repeat_until。状态为本地 passport.json 原子文件，零服务器零数据库；支持 resume/rewind/replay 选择性恢复。README 提示产品处于 pre-1.0，接口可能变动。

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

- 把散文式 SKILL.md 清单编译为可执行 lightflow.yaml DAG
- operator_action 检查点以 exit 2 挂起进程，支持跨进程 resume
- 磁盘状态 passport.json 存共享 payload、阶段输出与审计 stamp 日志
- README 报告 N=20 对照基准：turns −18%、tokens −23%、时间 −21%

## 适用场景

- 把带审批环节的多步 agent 流程改成可审计的 DAG
- 长对话中上下文压缩后仍可确定性恢复的工作流
- 失败后只重跑失败子图、避免重复副作用的操作流程

## 场景标签

`工作流自动化` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L1: # Lightflow: Deterministic DAG Workflow Engine for Python and AI Agents
> L7: **Lightflow** replaces the prose checklist with an executable DAG (`lightflow.yaml`). Mechanical steps become Python
> L46: Lightflow is a pure-Python package (`PyYAML` and `jsonschema`, with zero-dependency stdlib fallbacks from a checkou

## 星数曲线

```mermaid
xychart-beta
    title "google/lightflow 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-12", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2027-01-02"]
    y-axis "stars" 18 --> 43
    line [20, 21, 22, 25, 27, 31, 35, 37, 39, 41, 41]
```

2026-12-03 20 → 2027-01-02 41（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `dfe5a7ef3a05` · [字段定义](../../DATASET.md)*
