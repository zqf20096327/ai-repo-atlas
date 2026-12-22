# google/lightflow

⭐ 35 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/google/lightflow) · [官网](https://google.github.io/lightflow/) · 组织维护

**为 AI Agent 提供本地 DAG 工作流编排与人审检查点**

Lightflow 是一个纯 Python 的本地优先 DAG 工作流编译与执行引擎，把散文式 SKILL.md 检查清单转换为可执行的 lightflow.yaml 清单。机制上以 python_action 承载确定性步骤，operator_action 作为 exit 2 挂起的人/主 Agent 审批检查点，subagent_action 委派隔离子 Agent，中间数据经 passport.json 落盘传递，失败后 lightflow resume 仅重跑失败子图。无服务器或守护进程，状态为本地 JSON 账本。限制：不支持分布式多机执行与共享多用户状态；subagent 的隔离指全新 LLM 上下文而非 OS 沙箱。面向构建和运行 Agent 技能的开发者。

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

- operator_action 检查点通过 exit 2 挂起进程并输出 JSON Schema 与 resume 命令
- 中间数据落盘（passport.json），失败后仅重跑失败子图
- subagent_action 提供受控工具集（READ_WRITE/READ_ONLY/NONE）的子 Agent 委派
- 提供 8 个可运行示例与 prose 清单转换技能 create_lightflows

## 适用场景

- 把含审批环节的多步 Agent 技能改写为可恢复的确定性工作流
- 需要在人工检查点后跨多次 CLI 调用继续执行的有副作用任务
- 构建带隔离子 Agent 与工具白名单的委派式 Agent 流程

## 场景标签

`工作流自动化` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: **Lightflow** replaces the prose checklist with an executable DAG (`lightflow.yaml`). Mechanical steps become Python
> L44: Lightflow is a pure-Python package (`PyYAML` and `jsonschema`, with stdlib fallbacks from a checkout) with no serve
> L66: - **You need distributed multi-machine execution.** Local in-process DAG parallelism is supported via `max_concurre

## 星数曲线

```mermaid
xychart-beta
    title "google/lightflow 星数(近 8 点)"
    x-axis ["2026-11-23", "2026-11-28", "2026-12-05", "2026-12-12", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 18 --> 36
    line [19, 20, 21, 22, 25, 27, 31, 35]
```

2026-11-23 19 → 2026-12-22 35（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `1a14ed6bb244` · [字段定义](../../DATASET.md)*
