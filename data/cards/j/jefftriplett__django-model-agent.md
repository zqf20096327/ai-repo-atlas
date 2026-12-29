# jefftriplett/django-model-agent

⭐ 13 · Python · NOASSERTION · 推送 2026-11-01 · [GitHub](https://github.com/jefftriplett/django-model-agent) · [官网](https://django-model-agent.readthedocs.io)

**把 Django 模型声明式绑定到 Pydantic AI Agent 的库**

以 Django Ninja ModelSchema 风格的声明式 API，将 Django 模型实例绑定到 pydantic-ai Agent：指定字段生成 schema，字段值随每次请求重读注入 instructions。提供 ModelTool/ReadOnlyTool/UpdateTool 工具类与装饰器注册、结构化输出、工具执行前人工确认、按状态隐藏工具、数据库内会话记忆、字段变更/工具调用/token 审计、用量上限，均为 pydantic-ai capability，可组合。需 Python 3.13+、Django 5.2+、pydantic-ai 2.22+；声明为实验性项目，API 会变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 声明式绑定：选择暴露给 Agent 的 Django 模型字段
- 工具执行前人工确认（requires_confirmation）与按工作流状态隐藏工具
- 字段变更、工具调用与 token 用量的审计能力，按 run/agent/project 限额
- 会话记忆存于数据库（DjangoMemoryCapability）

## 适用场景

- 给 Django 应用里的模型实例接一个能读写其字段的 Agent
- 需要工具调用前人工审批与变更审计的 LLM 工作流
- 按角色用字段集（field sets）控制 Agent 可见数据范围

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: A Django Ninja-style abstraction for binding Django models to Pydantic AI Agents.
> L78: - **Composable**: everything is a pydantic-ai capability, usable with a plain

## 星数曲线

```mermaid
xychart-beta
    title "jefftriplett/django-model-agent 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-11-30 13 → 2026-12-29 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `63e22d007418` · [字段定义](../../DATASET.md)*
