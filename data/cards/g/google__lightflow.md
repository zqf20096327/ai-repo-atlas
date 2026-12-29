# google/lightflow

⭐ 41 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/google/lightflow) · [官网](https://google.github.io/lightflow/) · 组织维护

**面向 Python 与 AI agent 的本地优先 DAG 工作流编译执行引擎**

将 prose 形式的 SKILL.md 清单替换为可执行的 lightflow.yaml DAG：机械步骤用 python_action，人工/主 agent 签核用 operator_action 检查点（exit 2 挂起并打印 resume 命令），长外部等待用 polling_policy，隔离子 agent 用 subagent_action，受限循环用 repeat_until。状态以原子 JSON（passport.json）落盘，零服务器零数据库；支持失败子图选择性恢复（resume/rewind/replay）、JSON Schema 参数校验与声明式副作用审计。附 N=20 配对基准对比 prose runbook 的 turns/tokens/耗时数据。安装提供 pip/uv/pipx 与源码方式，当前为 pre-1.0，接口可能变动。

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

- operator_action 检查点以 exit 2 挂起进程，支持跨进程暂停与恢复
- passport.json 追加式本地状态，失败时仅重跑子图不重复上游副作用
- subagent_action 提供隔离上下文、toolset 契约与 JSON Schema 校验
- dry_run 声明式副作用摘要与 SHA-256 受保护路径篡改检测

## 适用场景

- 把含人工审批环节的多步骤 agent 流程固化为可重放的 DAG
- 长对话中让 agent 驱动带副作用的工作流并避免上下文膨胀
- 在会话压缩后从磁盘状态确定性恢复未完成阶段

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L1: # Lightflow: Deterministic DAG Workflow Engine for Python and AI Agents
> L7: **Lightflow** replaces the prose checklist with an executable DAG (`lightflow.yaml`). Mechanical steps become Python
> L46: Lightflow is a pure-Python package (`PyYAML` and `jsonschema`, with stdlib fallbacks from a checkout) with a lightw

## 星数曲线

```mermaid
xychart-beta
    title "google/lightflow 星数(近 11 点)"
    x-axis ["2026-11-30", "2026-12-05", "2026-12-12", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-29"]
    y-axis "stars" 18 --> 43
    line [20, 21, 22, 25, 27, 31, 35, 37, 39, 41, 41]
```

2026-11-30 20 → 2026-12-29 41（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `649c380fbec2` · [字段定义](../../DATASET.md)*
