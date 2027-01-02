# alpacachen/dsh-kanban

⭐ 28 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/alpacachen/dsh-kanban) · 个人维护 · 中文 README

**给 DeepSeek Harness 用户与 AI Agent 共用的看板与工作流插件**

DeepSeek Harness（DSH）的插件，提供两种协作模式：Kanban 模式由人或 Agent 通过 19 个内置看板工具创建、更新卡片，支持搜索、优先级/标签/到期过滤、截图与评论留档，可把卡片带入新对话继续；Workflow 模式让用户用对话定义可复用流程，AI 按顺序执行阶段，在人工审核点暂停等待批准、反馈或停止，支持定时创建任务、按历史记录优化流程、失败阶段重试与崩溃后恢复。需 DSH 0.3.0-rc.2，Workflow 需先在 DSH 配置执行模型；Workflow 阶段串行执行，工具并发与重试遵循 DSH。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 19 个内置看板工具供 Agent 拆解目标、写验收标准并建卡
- 对话式定义可复用工作流，AI 按阶段执行并设人工审核点
- 支持一次性/每日/按星期几的定时任务创建
- 崩溃后可核对旧执行再重试，已完成上游阶段保留

## 适用场景

- 和 Agent 共用一个看板，拆解目标并跟踪任务进度
- 把固定流程交给 AI 按阶段自动执行，在审核点把关
- 定时让工作流自动生成任务并输出交付物

## 场景标签

`工作流自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L12: One plugin, two ways to work. Use **Kanban** to organize tasks and decide what happens next. Use **Workflow** to gi
> L58: Describe a process once, then give it new inputs. AI runs its stages using DSH's normal tools and authorization; yo
> L95: - **Native DSH execution.** Workflow adds orchestration and human review, with no separate tool-permission system o

## 星数曲线

```mermaid
xychart-beta
    title "alpacachen/dsh-kanban 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-16", "2026-12-22", "2027-01-01", "2027-01-02"]
    y-axis "stars" 24 --> 29
    line [26, 25, 26, 27, 28, 28]
```

2026-12-03 26 → 2027-01-02 28（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `2d59a2c40ff4` · [字段定义](../../DATASET.md)*
