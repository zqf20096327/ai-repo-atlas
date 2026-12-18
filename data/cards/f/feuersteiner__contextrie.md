# feuersteiner/contextrie

⭐ 62 · TypeScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/feuersteiner/contextrie) · [官网](https://discord.gg/2xS7TEzGvc) · 个人维护

**给长跑 Agent 开发者的上下文筛选与编排工具包**

Contextrie 是面向长期运行 agent 工作流的上下文工程工具包：对项目文件做索引与元数据标注，按任务对来源进行判断与筛选，组合出任务专属上下文写入 .contextrie/context.md。可两种方式使用：以 @contextrie/core 与 @contextrie/parsers 作为库嵌入自有 agent 系统，或用 npm 全局安装的 CLI 索引本地文件并组合上下文。解析器支持 .csv/.md/.txt。项目声明处于早期开发阶段，可能出现破坏性变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- CLI 索引项目文件并按任务组合上下文到 .contextrie/context.md
- 提供 @contextrie/core（TypeScript 契约与核心 agent）与 @contextrie/parsers（csv/md/txt 解析）
- 支持 --openai-base-url 指向 OpenAI 兼容的服务商
- 示例覆盖索引-判断-组合的端到端流程

## 适用场景

- 为多步骤长任务 agent 系统筛选与编排任务上下文
- 在自有 agent 代码中以库形式管理上下文来源
- 索引本地代码库生成特定任务的摘要上下文

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L16: AI agents get worse as irrelevant context piles up. Contextrie helps you select, index, judge, and compose the righ
> L18: Contextrie is a context-engineering toolkit for agent workflows.
> L22: - as a library inside your own agent system with `@contextrie/core` and `@contextrie/parsers`

## 星数曲线

```mermaid
xychart-beta
    title "feuersteiner/contextrie 星数(近 4 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-26", "2026-12-18"]
    y-axis "stars" 60 --> 63
    line [62, 61, 62, 62]
```

2026-11-19 62 → 2026-12-18 62（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `a269939a9acd` · [字段定义](../../DATASET.md)*
