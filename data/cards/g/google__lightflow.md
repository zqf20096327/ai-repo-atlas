# google/lightflow

⭐ 39 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/google/lightflow) · [官网](https://google.github.io/lightflow/) · 组织维护

**给 AI Agent 用的本地 DAG 工作流编译与执行引擎**

以 lightflow.yaml 清单替代 prose 型 SKILL.md 检查清单的 Python DAG 工作流引擎：机械步骤编译为 python_action，人工/主 Agent 审批为 operator_action 检查点（进程以 exit 2 暂停并给出 resume 命令），支持 polling_policy、隔离上下文的 subagent_action 与有界 repeat_until 循环。状态存于本地 passport.json 追加式账本，支持失败子图选择性恢复、JSON Schema 参数校验与秘密脱敏。纯 Python 实现，无服务端或守护进程，通过 CLI 由 Agent 驱动。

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

- operator_action 检查点以 exit 2 暂停进程并生成 lightflow resume 命令
- passport.json 追加式本地状态账本，resume 仅重跑失败子图
- subagent_action 提供隔离 LLM 上下文与 READ_WRITE/READ_ONLY/NONE 工具集契约
- repeat_until 在编译期静态展开为无环 DAG

## 适用场景

- 让 Agent 执行带副作用的多步骤流程，失败后不重复已完成阶段
- 在关键发布/发送步骤插入人工审批检查点
- 把现有 SKILL.md 流程转换为可执行的 YAML 清单
- 跨多次 CLI 调用或压缩后的 Agent 会话恢复运行

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L1: # Lightflow: Deterministic DAG Workflow Engine for Python and AI Agents
> L7: **Lightflow** replaces the prose checklist with an executable DAG (`lightflow.yaml`). Mechanical steps become Python
> L50: |**Manifest (`lightflow.yaml`)**|Declarative YAML or JSON file defining `actions` (Python import paths) and `stages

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `e18ee7a9b98e` · [字段定义](../../DATASET.md)*
