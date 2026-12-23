# google/lightflow

⭐ 37 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/google/lightflow) · [官网](https://google.github.io/lightflow/) · 组织维护

**AI agent 的本地 DAG 工作流编译执行引擎**

面向编写 agent skills 的开发者：把散文式 SKILL.md 清单转成可执行的 lightflow.yaml DAG。机械步骤用 python_action，人工/主 agent 签核用 operator_action 检查点（exit 2 暂停进程，print 指令与 resume 命令），长时等待用 polling_policy，隔离子代理用 subagent_action。状态存于本地 passport.json 追加式账本，失败后 resume 仅重跑失败子图。纯 Python 包，无服务端守护进程；声明 pre-1.0 接口可能变动。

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

- operator_action 检查点支持人工/主 agent 签核，进程暂停后可跨会话恢复
- passport.json 追加式状态账本与选择性 resume（不重跑已完成上游阶段）
- subagent_action 以隔离子代理执行阶段并做 JSON Schema 校验
- 提供 create_lightflows 技能把既有 SKILL.md 转为清单

## 适用场景

- 把带副作用的多步骤 agent 流程固化为可恢复的 DAG
- 在 agent 对话中途插入人工审核检查点
- 为 SKILL.md 流程加入参数 schema 校验与安全重试

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L1: # Lightflow: Deterministic DAG Workflow Engine for Python and AI Agents
> L7: **Lightflow** replaces the prose checklist with an executable DAG (`lightflow.yaml`). Mechanical steps become Python

## 星数曲线

```mermaid
xychart-beta
    title "google/lightflow 星数(近 9 点)"
    x-axis ["2026-11-24", "2026-11-28", "2026-12-05", "2026-12-12", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 18 --> 38
    line [19, 20, 21, 22, 25, 27, 31, 35, 37]
```

2026-11-24 19 → 2026-12-23 37（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `7ea587e8c4a0` · [字段定义](../../DATASET.md)*
