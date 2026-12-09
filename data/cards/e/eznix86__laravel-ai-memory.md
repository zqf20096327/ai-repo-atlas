# eznix86/laravel-ai-memory

⭐ 32 · PHP · MIT · 推送 2026-10-26 · [GitHub](https://github.com/eznix86/laravel-ai-memory) · [官网](https://packagist.org/packages/eznix86/laravel-ai-memory) · 个人维护

**为 Laravel AI SDK 的 Agent 提供长期记忆的 PHP 包**

一个 Laravel 包，把 agent 的长期记忆存进一张带 pgvector 的 PostgreSQL 表：每轮对话后由队列任务用 LLM 抽取事实，按用户（或团队）隔离存储；检索时用嵌入模型按当前 prompt 召回相关记忆注入上下文；每周定时任务合并同主题记忆并归档衰减项。要求 PHP 8.4+、Laravel 12.62+/13.15+、Laravel AI SDK 1.3+、PostgreSQL、队列 worker 及支持结构化输出的 LLM 与嵌入模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单张 PostgreSQL 表存储长期记忆，迁移自动添加 pgvector 扩展
- 每轮对话后 LLM 抽取事实，LLM 判重与合并
- RecallMemory 按嵌入向量检索记忆注入 prompt
- 提供单元/特性/eval 三级测试方案，Memories::fake() 无需模型调用

## 适用场景

- 让客服 agent 记住用户身份、偏好与工作方式
- 为团队共享 agent 记忆（owner 指向团队）
- 从设置页或应用事件向 agent 注入事实

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: Long-term memory for agents of the Laravel AI SDK, in one PostgreSQL table.
> L18: - Laravel AI SDK 1.3+

## 星数曲线

```mermaid
xychart-beta
    title "eznix86/laravel-ai-memory 星数(近 3 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-12-09"]
    y-axis "stars" 30 --> 33
    line [31, 32, 32]
```

2026-11-10 31 → 2026-12-09 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `c3e1edc3def2` · [字段定义](../../DATASET.md)*
