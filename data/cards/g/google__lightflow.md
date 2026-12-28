# google/lightflow

⭐ 41 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/google/lightflow) · [官网](https://google.github.io/lightflow/) · 组织维护

**面向 AI Agent 的本地 DAG 工作流编译与执行引擎**

纯 Python 的 DAG 工作流引擎：用 lightflow.yaml 声明式定义阶段，将机械步骤编译为 python_action，人审/主 Agent 签核为 operator_action 检查点，支持 subagent_action 隔离子代理、repeat_until 有界循环与 polling_policy。以 exit 2 暂停进程并输出 resume 命令，状态存于本地 passport.json 账本，支持失败子图选择性恢复、rewind/replay 与审计戳。无服务端或守护进程，依赖 PyYAML 与 jsonschema。README 自述 pre-1.0，接口可能变更，建议固定版本标签安装。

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

- prose SKILL.md 清单转可执行 DAG，数据留在磁盘（自述基准中减少 18% 轮次、23% 上下文 token）
- operator_action 检查点经 exit 2 挂起进程，跨 CLI 调用从磁盘恢复
- passport.json 追加式状态账本，支持 resume/rewind/replay 选择性恢复与审计戳
- subagent_action 隔离上下文与工具集，含 post_condition、受保护路径篡改检测等防护机制

## 适用场景

- 让编码 Agent 驱动多阶段、有副作用且需人工审核的流程
- 将既有 SKILL.md 操作手册转成可恢复、可校验的工作流清单
- 需要跨会话/定时任务断点续跑的本地自动化

## 场景标签

`工作流自动化` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: **Lightflow** replaces the prose checklist with an executable DAG (`lightflow.yaml`). Mechanical steps become Python
> L44: Lightflow is a pure-Python package (`PyYAML` and `jsonschema`, with stdlib fallbacks from a checkout) with no serve
> L67: - **You need distributed multi-machine execution.** Local in-process DAG parallelism is supported via `max_concurre

## 星数曲线

```mermaid
xychart-beta
    title "google/lightflow 星数(近 11 点)"
    x-axis ["2026-11-29", "2026-12-05", "2026-12-12", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-28"]
    y-axis "stars" 18 --> 43
    line [20, 21, 22, 25, 27, 31, 35, 37, 39, 41, 41]
```

2026-11-29 20 → 2026-12-28 41（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `7e874464747d` · [字段定义](../../DATASET.md)*
