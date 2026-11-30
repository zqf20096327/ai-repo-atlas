# feuersteiner/contextrie

⭐ 62 · TypeScript · MIT · 推送 2026-11-25 · [GitHub](https://github.com/feuersteiner/contextrie) · [官网](https://discord.gg/2xS7TEzGvc) · 个人维护

**为长程 agent 任务筛选与组织上下文的工具包**

面向 agent 工作流的上下文工程工具集，提供两条使用路径：作为库（@contextrie/core 与 @contextrie/parsers）嵌入自建 agent 系统，或作为本地 CLI 索引项目文件并按任务组装上下文到 .contextrie/context.md。机制包括索引源文件生成元数据、按任务对源进行判定、组装最终上下文；支持 --openai-base-url 指向 OpenAI 兼容服务。项目处于早期开发阶段，声明可能出现破坏性变更，使用 bun 进行本地开发。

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

- 提供库（core/parsers）与 CLI 两种使用方式
- 索引 .csv/.md/.txt 文件并生成带元数据的源
- 按任务判定相关源并组装上下文文件 context.md
- 支持 --openai-base-url 对接 OpenAI 兼容服务

## 适用场景

- 长程 agent 任务中控制送入模型上下文的相关性
- 为本地项目文件建立索引并按任务生成上下文
- 在自己编写的 agent 系统中集成上下文组装能力

## 场景标签

`Agent 记忆` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L16: AI agents get worse as irrelevant context piles up. Contextrie helps you select, index, judge, and compose the righ
> L18: Contextrie is a context-engineering toolkit for agent workflows.
> L22: - as a library inside your own agent system with `@contextrie/core` and `@contextrie/parsers`

## 星数曲线

```mermaid
xychart-beta
    title "feuersteiner/contextrie 星数(近 6 点)"
    x-axis ["2026-10-28", "2026-11-06", "2026-11-08", "2026-11-20", "2026-11-26", "2026-11-30"]
    y-axis "stars" 59 --> 63
    line [61, 60, 62, 61, 62, 62]
```

2026-10-28 61 → 2026-11-30 62（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `208c89ee03d9` · [字段定义](../../DATASET.md)*
