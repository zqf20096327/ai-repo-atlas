# getyourguide/abt-core

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/getyourguide/abt-core) · [官网](http://code.getyourguide.com/abt-core/) · 组织维护

**把 Markdown/YAML 定义的 AI agent 编译、测试并交付到生产的框架**

GetYourGuide 开发的 Agent Build Tool（abt），以 Markdown+YAML 文件定义 agent，通过 abt compile 在运行前校验名称与引用；提供测试（精确匹配、schema、LLM judge）与 abt bench 基准对比质量和 token 消耗，可接入 CI。工作流由 trigger/source/exposure 组成，对接 Slack、Jira、GitHub 事件，可通过 Redis 拆分监听与运行并横向扩展。内置 Slack、Jira、GitHub、Confluence、email、Datadog、Databricks 及任意 MCP server 集成。需 Python 3.12+ 与 uv，处于 alpha 阶段，minor 版本可能包含破坏性变更。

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

- agent 以 Markdown 文件+YAML 配置定义，自定义工具为 Python 函数
- abt compile 静态校验引用；compile/graph/docs/test --dry-run 不调用模型
- abt bench 对比变更前后的回答质量与 token 用量，可加入 CI 门禁
- 以 dry-run/mock 源在本地试运行 Slack/Jira/GitHub 工作流，不实际发布

## 适用场景

- 让 agent 响应 Slack/Jira/GitHub 真实事件并自动处理工单
- 在 CI 中拦截使回答质量明显变差的 prompt 或模型改动
- 评估更换更便宜模型带来的质量与 token 成本变化

## 场景标签

`Agent 框架` `工作流自动化` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L4:  Write AI agents as files. Test them like code. Run them where your team already works.
> L27: - **Catch breakage before it ships.** `abt compile` reads every file and checks that names and references line up, 
> L59: You'll need Python 3.12+ and uv. `compile`, `graph`, `docs generate` and `test --dry-run` never call the model, so 

## 星数曲线

```mermaid
xychart-beta
    title "getyourguide/abt-core 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-05 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `672aa0f5f679` · [字段定义](../../DATASET.md)*
