# smithersai/smithers

⭐ 469 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/smithersai/smithers) · [官网](https://smithers.sh) · 组织维护

**为开发者提供带构建式缓存的持久化 TypeScript 编码代理工作流引擎**

基于 Effect 4 的持久化工作流引擎，将 coding-agent 编排以类型化 flow 表达：先经 Action.make/Flow.make 生成可打印的步骤图再执行；步骤通过 idempotencyKey、fileBoundary、implementationVersion 标识，下游按上游输出字节哈希判定复用，编辑 flow 或重跑后保留未变更步骤的结果。提供 smthrs CLI、smithers-ci 增量 CI 基准工具与 smithers.sh 浏览器界面，可经 BYOA MCP 接入外部 agent。仅支持 TypeScript 项目，需 Node.js 22.19+。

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

- 计划先行的 flow 构建机制，执行前可打印步骤图
- 按读取内容标识步骤，上游输出不变时复用已完成步骤
- smithers-ci 提供基于内核记录的增量 CI 重放基准
- smithers.sh 支持经 BYOA MCP 挂接 Claude Code、Codex 等 agent

## 适用场景

- 将 issue 自动转为带测试的代码改动供人工审查
- 修改 agent flow 后无需从头重跑未变更步骤
- 对 agent 驱动的 CI 流程做增量重放与耗时对比

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L21: Smithers maintains your codebase. It turns issues into tested changes for you to review. Flows beside your code def
> L23: Smithers runs coding-agent backpressure as a typed **flow** on Effect 4 built around two choices:
> L118: Smithers (`smithersai/smithers`, smithers.sh) is the general-purpose core of the `smithersai/*` ecosystem: durable

## 星数曲线

```mermaid
xychart-beta
    title "smithersai/smithers 星数(近 10 点)"
    x-axis ["2026-11-19", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-12", "2026-12-18"]
    y-axis "stars" 449 --> 470
    line [450, 451, 450, 451, 452, 454, 460, 468, 469, 469]
```

2026-11-19 450 → 2026-12-18 469（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `fd815185f784` · [字段定义](../../DATASET.md)*
