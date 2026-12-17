# PerryLink/dsh-checkpoint-rewind

⭐ 34 · JavaScript · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/PerryLink/dsh-checkpoint-rewind) · [官网](https://www.npmjs.com/package/dsh-checkpoint-rewind) · 个人维护 · 中文 README

**给 DeepSeek Harness 提供三态检查点与一键 /rewind 回退的插件**

面向 DeepSeek Harness（dsh）的社区插件，在每次变更工具执行前用无副作用的 git 原语（stash create / commit-tree）捕获工作区快照，非 git 目录降级为硬链接增量的 copy 快照；检查点同时保存会话事件游标与插件配置。回退按固定顺序事务执行：守护检查点→恢复文件→恢复配置→从检查点边界 fork 新子会话，原会话历史保留。提供 /rewind、/checkpoint 命令、preview 只读影响报告、设置页时间线与逐文件选择性恢复；依赖 dsh storageDomain 持久化，bare profile 下命令返回结构化错误。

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

- 三态统一检查点：工作区、会话游标、配置一次捕获、一条命令恢复
- git 优先 provider 生成未引用快照对象，不触碰工作树与历史；非 git 目录降级为增量 copy
- 会话回退 fork 出新子会话，原会话历史一行不丢
- 回退前自动捕获守护检查点，可撤销回滚

## 适用场景

- AI 编码会话中出错后一键回退到任意检查点
- 在非 git 目录中为 agent 变更提供快照安全网
- 比较两个检查点的文件差异并选择性恢复部分文件
- 回退会话上下文但不截断原会话历史

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L9: 面向 DeepSeek Harness 的 rewind 能力接缝插件：每次变更前用无副作用的 git 原语捕获工作区，回退时先守护、再恢复文件、再恢复配置、最后 fork 会话——原会话历史一行不丢。
> L40: `dsh-checkpoint-rewind` 捕获一个**三态统一检查点**——工作区、会话游标与插件配置——并用一条经批准的命令恢复其中一个或全部。工作区快照优先走无副作用的 git 原语（`stash create` / `
> L97: 5. **fork 化会话回退** —— 会话回退通过官方 `Session.readonlyView().fork` 原语把事件重放到检查点边界，生成新的子会话（检查点无边界时回落到 `ctx.sessionData.creat

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-checkpoint-rewind 星数(近 8 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-25", "2026-12-02", "2026-12-13", "2026-12-17"]
    y-axis "stars" 29 --> 36
    line [30, 31, 32, 33, 34, 35, 34, 34]
```

2026-11-18 30 → 2026-12-17 34（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `8d1fcdef95d0` · [字段定义](../../DATASET.md)*
