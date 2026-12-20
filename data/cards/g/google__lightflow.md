# google/lightflow

⭐ 27 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/google/lightflow) · [官网](https://google.github.io/lightflow/) · 组织维护

**给 AI agent 用的本地 DAG 工作流编译与执行引擎**

将 SKILL.md 类散文清单转换为可执行的 lightflow.yaml DAG：机械步骤用 python_action，需人工或 agent 审批的步骤为 operator_action 检查点（以 exit 2 挂起进程并打印恢复命令）。状态以 append-only 的 passport.json 存于本地磁盘，resume 只重跑失败子图。纯 Python 包，无服务器或守护进程，单线程顺序执行、不支持并发与多用户共享状态。定位为 pre-1.0（0.x），接口可能变动，需固定版本标签安装。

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

- human-in-the-loop 检查点：exit 2 挂起 + lightflow resume 选择性恢复
- passport.json 本地 append-only 状态账本与审计 stamp 日志
- run_after 依赖排序 + JSON Schema 门控校验 + 失败子图安全重试
- README 内附对照基准（N=20，报告 turns/tokens/耗时变化）

## 适用场景

- 把多步骤 agent 技能改造成可重试、可恢复的工作流
- 数据报告/发布流程中插入人工审批检查点
- 跨多次 CLI 调用或压缩后的 agent 会话恢复长时间任务

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: **Lightflow** replaces the prose checklist with an executable DAG (`lightflow.yaml`). Mechanical steps become Python
> L44: Lightflow is a pure-Python package (`PyYAML` and `jsonschema`, with stdlib fallbacks from a checkout) with no serve
> L71: |**Distributed Orchestrators**|Temporal, Prefect, Airflow|Server daemon + database|Distributed workers|Zero daemon 

## 星数曲线

```mermaid
xychart-beta
    title "google/lightflow 星数(近 6 点)"
    x-axis ["2026-11-21", "2026-11-28", "2026-12-05", "2026-12-12", "2026-12-19", "2026-12-20"]
    y-axis "stars" 18 --> 28
    line [19, 20, 21, 22, 25, 27]
```

2026-11-21 19 → 2026-12-20 27（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `75f54efe51da` · [字段定义](../../DATASET.md)*
