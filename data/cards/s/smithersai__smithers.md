# smithersai/smithers

⭐ 472 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/smithersai/smithers) · [官网](https://smithers.sh) · 组织维护

**TypeScript 编码代理流程的持久化执行引擎，带构建式缓存**

基于 Effect 4 的持久化工作流引擎，将编码代理流程定义为带类型的 flow：先以纯 schema 声明并构建可打印的步骤图，再运行；每个步骤可声明 idempotencyKey、fileBoundary、implementationVersion 等属性，下游键对上游输出字节做哈希，从而在修改流程或上游重跑输出不变时复用已完成步骤而非从头执行。提供 smthrs CLI、@smthrs/* SDK 与 smithers-ci 增量 CI 工具，面向在自有仓库中运行与编排编码代理（Claude Code、Codex 等）的开发者。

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

- 以 Effect 4 类型化 flow 定义编码代理流程，运行前可打印步骤图
- 步骤按输入/输出字节哈希判定缓存，改流程可保留已完成步骤
- 附 smithers-ci：追踪文件输入复用未变更检查，按历史 PR 排序疑似失败项
- Open Smithers 网页端支持浏览文件、审阅 diff 并经 BYOA MCP 接入自有代理

## 适用场景

- 把 issue 转为带测试的代码变更供人工审阅
- 重构代理流程时不重跑输入未变的步骤
- 为 TypeScript 仓库做增量 CI，先跑可能失败的检查

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L21: Smithers maintains your codebase. It turns issues into tested changes for you to review. Flows beside your code def
> L23: Smithers runs coding-agent backpressure as a typed **flow** on Effect 4 built around two choices:
> L120: Smithers (`smithersai/smithers`, smithers.sh) is the general-purpose core of the `smithersai/*` ecosystem: durable

## 星数曲线

```mermaid
xychart-beta
    title "smithersai/smithers 星数(近 10 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-12", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-26"]
    y-axis "stars" 449 --> 474
    line [451, 452, 454, 460, 468, 469, 470, 471, 472, 472]
```

2026-11-27 451 → 2026-12-26 472（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `4e1f67200ab7` · [字段定义](../../DATASET.md)*
